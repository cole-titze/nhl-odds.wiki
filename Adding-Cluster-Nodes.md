# Adding cluster nodes

How to add a Raspberry Pi to the K3s cluster as a worker, or as another control-plane node. The playbooks live in [ansible-setup](https://github.com/cole-titze/ansible-setup); run them from the Mac, in that repo. Examples use `node05` at `10.42.0.23`.

## 1. Prepare the Pi

1. **Flash the OS.** Raspberry Pi Imager → Raspberry Pi OS Lite (64-bit), the same Debian release as the other nodes (`cat /etc/os-release` on node02). In the Imager's OS customisation:
   - hostname `node05`
   - user `pi` (the playbooks connect as `pi`)
   - enable SSH, **public-key only**, and paste the key from step 2
   - timezone America/Chicago; no Wi-Fi, use Ethernet
2. **Make an SSH key on the Mac** (one key per host, named after it), before flashing so the Imager can install it:
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/node05 -C "pi@node05"
   ```
   It must live at `~/.ssh/node05` because the inventory points at that path.
3. **Give it a fixed IP.** Boot it on Ethernet, find its lease, then add a DHCP reservation for its MAC in Pi-hole on node04 (`10.42.0.2`). Add the same reservation on the backup Pi (`10.42.0.3`), which takes over DHCP when node04 is down. Reboot the Pi so it picks up the reserved address.
4. **Check SSH from the Mac:**
   ```bash
   ssh -i ~/.ssh/node05 pi@10.42.0.23 hostname
   ```
   Accept the host key; Ansible needs it in `known_hosts`. If the IP was used by an old Pi, run `ssh-keygen -R 10.42.0.23` first.
5. **Optional, NVMe/SSD boot:** set the boot order (`sudo raspi-config` → Advanced → Boot Order) and copy the OS to the drive before going further. Longhorn stores volumes in `/var/lib/longhorn`, so a worker needs the disk space there.

## 2. Add it to the inventory

In ansible-setup:

- `inventories/inventory.ini`: add `node05 ansible_host=10.42.0.23 ansible_ssh_private_key_file=~/.ssh/node05` under `[nodes]` for a worker, or under `[control_plane]` for a control-plane node.
- `inventories/host_vars/node05.yml`: give it its own nightly update slot (`update_cron_hour` / `update_cron_minute`) that doesn't collide with the others. Take the current slots from the maintenance table in the ansible-setup README, and add the new node to that table. Workers patch before node01 (03:30).
- If its own DNS resolver is loopback (it runs Pi-hole, like node04), also set `k3s_resolv_conf: /etc/k3s-resolv.conf`.

Check that Ansible can reach it:

```bash
ansible -i inventories/inventory.ini node05 -m ping
```

## 3. Run the playbooks

```bash
# OS setup (packages, timezone, cron cleanup)
ansible-playbook -i inventories/inventory.ini raspberry-pi-playbooks/setup/raspberry-pi-setup.yml --limit node05

# Join K3s. This is the full cluster playbook, without --limit: it reads node01's join token and
# re-applies every app, which also picks up per-node things like the nhl-odds DB backup CronJob.
# It may reboot node05 once to turn on memory cgroups.
ansible-playbook -i inventories/inventory.ini raspberry-pi-playbooks/cluster/kubernetes/raspberry-pi-cluster.yml

# Nightly patching cron on the new node (included in the run above; this re-runs only that part)
ansible-playbook -i inventories/inventory.ini raspberry-pi-playbooks/cluster/kubernetes/raspberry-pi-cluster.yml -t node-maintenance

# Backup Pi's nightly DB pull: its host list comes from [nodes]
ansible-playbook -i inventories/inventory.ini raspberry-pi-playbooks/utilities/backup-node-db-pull.yml
```

## 4. Check it

```bash
kubectl get nodes -o wide                                   # node05 Ready, same K3s version
kubectl get node node05 -o jsonpath='{.spec.podCIDR}'       # set (empty = see the note below)
kubectl get pods -A -o wide --field-selector spec.nodeName=node05   # node-exporter, kured, longhorn, traefik Running
kubectl -n longhorn-system get nodes.longhorn.io            # node05 Ready + schedulable
```

**Empty podCIDR:** clusters built with the pod range equal to the service range (`10.43.0.0/16`) can't hand a new node one. Its pods then sit in ContainerCreating. Patch in an unused /24, e.g. `kubectl patch node node05 -p '{"spec":{"podCIDR":"10.43.4.0/24","podCIDRs":["10.43.4.0/24"]}}'`. Clusters rebuilt with separate pod and service ranges don't need this.

## 5. Spread the workloads

Some settings assume the current worker count (node02–04):

- ansible-setup `nhl-odds/nhl-odds-template.yml`:
  - CNPG `instances: 3` (one per worker; anti-affinity is required, so instances can't exceed workers)
  - webapi `replicas: 3` (one per worker)
  - frontend `replicas: 6` (two per worker)
- `retirement-calculator-template.yml`: `replicas: 2`.

Raise these if you want the new node used. Longhorn keeps one replica per worker, and existing volumes don't move by themselves.

Then update the docs and skills that list nodes by name:

- ansible-setup README: maintenance table, cluster services, logs
- `raspberry-pi-playbooks/cluster/README.md`
- the `check-update-logs` and `k8s-major-upgrade` skills in claude-skills

## Adding a control-plane node

The cluster runs a **single server** (node01) on K3s's default SQLite datastore. A second server can't join that; the datastore must be embedded etcd first.

- **Use an odd count: 1 or 3 servers.** Two servers is *less* available than one, because etcd loses quorum if either goes down.
- **Convert node01:** add `cluster-init: true` to `/etc/rancher/k3s/config.yaml` and restart `k3s`. K3s migrates the SQLite data into etcd on that start. Take a DB backup and an etcd/SQLite copy (`/var/lib/rancher/k3s/server/db`) first. Easier: set `cluster-init` while doing a full rebuild.
- **Join the new server:** install K3s with `server` instead of an agent, pointing at node01:
  ```bash
  INSTALL_K3S_VERSION=<k3s_version> K3S_TOKEN=<node01 /var/lib/rancher/k3s/server/token> \
    ~/k3s_install.sh server --server https://10.42.0.20:6443 \
    --cluster-cidr <same as node01> --service-cidr <same as node01> --flannel-backend=host-gw
  ```
  The CIDR and flannel flags, and the `disable: [traefik]` config, **must match node01**. The playbook today only installs a server on `groups['control_plane'][0]`, so this step needs a playbook change (or is done by hand).
- **Make it match node01:**
  - control-plane taints and cordon
  - Longhorn `allowScheduling=false`
  - the `--reboot` maintenance flag, and a patch slot after the workers but not at the same time as node01, so etcd keeps quorum
- **API address:** the Mac kubeconfig and the worker join URL point at `10.42.0.20` only. For real HA, add a fixed registration address (a DNS name or a virtual IP) in front of the servers.
