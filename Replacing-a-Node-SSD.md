# Replacing a node SSD

How to swap the NVMe drive in one of the cluster Pis (node01–04), because it is wearing out, failing or too small. Every node is a Pi 5 that boots from a single NVMe drive. That drive holds the OS, K3s, Longhorn's `/var/lib/longhorn`, and the nightly DB dumps in `/home/pi/backups/nhl-odds`. Do **one node at a time**.

## When

The Homelab Nodes dashboard's **Disks (SMART)** row and Prometheus's alerts (`prometheus.kubecluster/alerts`, `SmartCTL*`) cover:

| Alert | Meaning | Do |
|---|---|---|
| `SmartCTLDeviceWear` | at least 80% of rated endurance used | Plan a replacement in the next few months |
| `SmartCTLDeviceAvailableSpareUnderThreshold`, `SmartCTLDeviceMediaErrors`, `SmartCTLDeviceCriticalWarning`, `SmartCTLDeviceStatus` | the drive is failing | Replace soon. Clone while it still reads |
| `SmartCTLDDeviceTemperature` | above 75°C for 10 min | Fix cooling first (heatsink, airflow). This alone isn't a reason to replace the drive |

By hand: `sudo smartctl -a /dev/nvme0`.

## Pick a method

- **Clone (default, and the only one for node01).** Copy the old drive to the new one, then swap. The node keeps its identity: hostname, SSH host keys, K3s agent password, Longhorn replicas, and Pi-hole on node04. The cluster sees a normal reboot.
- **Reflash + rejoin (workers only).** Use this when the old drive is dead or unreadable. The node comes back as a new install: Longhorn rebuilds its copies and CNPG re-clones its DB instance (about 35 min over 100 Mb).

## What each node carries

| Node | While it's down | Extra care |
|---|---|---|
| node01 | K3s API is down (`kubectl`, CronJob scheduling, the Admin page's job starts). Pods that are already running keep serving. | Control plane on SQLite (`/var/lib/rancher/k3s/server/db`). **Clone only.** Reflashing means rebuilding the cluster. |
| node02, node03 | One CNPG instance (DB volumes have **1 Longhorn replica**, so that instance's data exists only on this drive), webapi/frontend pods, and its nightly `db-backup` CronJob. | If it holds the CNPG primary, CNPG switches over when the node is cordoned. |
| node04 | Same as the other workers, plus the primary **Pi-hole + unbound + DHCP** on the host. The backup Pi (`.3`) takes over DHCP after 3 missed pings (about 3 min). | Pi-hole isn't installed by a playbook. A reflash needs Pi-hole reinstalled and restored from a Teleporter backup. |

## Before you start

1. Do it in the daytime, outside 00:30–04:00 CT (backups, kured, the backup-Pi pull), and not right before the morning jobs (NhlAdd 3:00, predictor about 6:30).
2. Make sure the cluster is healthy:
   ```bash
   kubectl get nodes
   kubectl -n nhl-odds get cluster nhl-odds-database          # 3/3 ready, "Cluster in healthy state"
   kubectl -n longhorn-system get volumes.longhorn.io          # all "healthy"
   ```
3. Make sure a recent DB dump exists off-cluster: on the backup Pi, `ls -lh /home/pi/backups/nhl-odds | tail -3` shows today's dump (about 2.3G).
4. Hardware: the new NVMe drive (2230/2242/2280 to fit the HAT) and a **USB 3 NVMe enclosure** for the clone. The Pi 5 has only one M.2 slot.
5. node04 only: export Pi-hole's settings, in case you need to reflash: Pi-hole web UI → Settings → Teleporter → Export, or `sudo pihole-FTL --teleporter` on node04. Copy the file off the node.

## Method A: clone

### 1. Drain the node

Longhorn's drain policy (`node-drain-policy = block-if-contains-last-replica`) blocks draining any worker that holds the only copy of a CNPG volume, which is every worker. Let it through only once the volume has detached, then put the policy back afterwards:

```bash
kubectl -n longhorn-system patch settings.longhorn.io node-drain-policy --type merge -p '{"value":"allow-if-replica-is-stopped"}'

kubectl drain node0X --ignore-daemonsets --delete-emptydir-data --timeout=15m
```

- If the node holds the CNPG primary, the drain waits until CNPG has switched over to a replica (`kubectl -n nhl-odds get cluster nhl-odds-database -w`).
- The evicted CNPG instance stays **Pending**. That's expected: anti-affinity allows one instance per worker, and its volume is on this drive. The DB keeps running on 2 instances.
- node01: skip the drain (nothing schedules there). Stop K3s on the node in step 2 instead.

### 2. Copy the drive

Put the new drive in the USB enclosure and plug it into a **blue USB 3 port** on the node. Find it by transport, **not** by name: Longhorn's iSCSI volumes also show up as `sd*`.

```bash
lsblk -d -o NAME,TRAN,MODEL,SIZE            # the new drive is the one with TRAN=usb
```

Stop the services that write to the disk, so the copy is consistent:

```bash
sudo /usr/local/bin/k3s-killall.sh          # stops K3s and every container on the node, incl. DaemonSet pods
sudo systemctl stop pihole-FTL              # node04 only (the backup Pi takes over DHCP)
```

Stopping only the `k3s` / `k3s-agent` service isn't enough: the containers keep running and writing.

node01 only: keep a copy of the datastore and token on the old drive, and off the Pi, before cloning:

```bash
sudo tar czf /home/pi/k3s-server-db-$(date +%F).tgz -C /var/lib/rancher/k3s/server db token
```

Clone with [rpi-clone](https://github.com/geerlingguy/rpi-clone). It copies the partition table, then rsyncs the live root, so it handles a larger target and fixes the PARTUUIDs in `cmdline.txt` and `fstab`:

```bash
curl -fsSL https://raw.githubusercontent.com/geerlingguy/rpi-clone/master/install | sudo bash
sudo rpi-clone sdX                          # sdX = the TRAN=usb drive; answer yes to initialise it
```

Don't `dd` the running drive: its root filesystem is mounted read-write, so a raw copy can come out inconsistent. rpi-clone's rsync approach is safe on a live root once the services above are stopped.

### 3. Swap

```bash
sudo shutdown -h now
```

Unplug power, swap the drive in the HAT, take out the enclosure, power on. The boot order (`sudo rpi-eeprom-config`) already includes NVMe on every node.

### 4. Check it

```bash
ssh -i ~/.ssh/node0X pi@<ip> 'lsblk -d -o NAME,MODEL,SIZE; df -h /'      # the new model and size
kubectl get nodes                                                         # Ready
kubectl uncordon node0X
kubectl -n longhorn-system patch settings.longhorn.io node-drain-policy --type merge -p '{"value":"block-if-contains-last-replica"}'
kubectl -n nhl-odds get cluster nhl-odds-database                         # back to 3/3
kubectl -n longhorn-system get volumes.longhorn.io                        # all healthy
```

- The Pending CNPG instance starts again on its own volume. It only replays WAL; no full re-clone.
- node04: `pihole status`, and `tail /var/log/pihole-failover.log` on the backup Pi shows it handing DHCP back.
- The dashboard's Disks row shows the new drive with **Written** near 0. The **Drives reporting** panel shows 4.

## Method B: reflash + rejoin (workers)

### 1. Take the node out

Same Longhorn drain-policy patch and `kubectl drain` as in Method A (if the drive is dead, the drain may hang; add `--disable-eviction --force` once the CNPG switchover is done). Then forget the node's old storage and identity:

```bash
# The CNPG instance whose volume was on this drive (check the Longhorn volumes list for its PVC)
kubectl -n nhl-odds delete pvc nhl-odds-database-N --wait=false
kubectl -n nhl-odds delete pod nhl-odds-database-N
# CNPG creates a new instance (next serial) later. It stays Pending until the node is back, then re-clones.

kubectl delete node node0X
kubectl -n longhorn-system delete nodes.longhorn.io node0X
```

Longhorn rebuilds the 3-replica volumes (Prometheus, Grafana, Portainer) onto the new node once it's back.

### 2. Rejoin

Swap the drive, then follow [[Adding-Cluster-Nodes]] from step 1, with the **same hostname, IP and SSH key path** (keep the DHCP reservation). Differences from adding a brand-new node:

- The inventory and `host_vars` already have the node; skip section 2.
- New SSH host keys: on the Mac, `ssh-keygen -R <ip>` and `ssh-keygen -R node0X`. On the **backup Pi** too (its nightly pull uses `StrictHostKeyChecking=accept-new` and refuses a changed key): `ssh pi@10.42.0.3 'ssh-keygen -R <ip>'`.
- If the join fails with `Node password rejected`: `kubectl -n kube-system delete secret node0X.node-password.k3s`, then rerun the cluster playbook.
- node04: install Pi-hole + unbound on the host again, restore the Teleporter export, check `/etc/k3s-resolv.conf` (`k3s_resolv_conf` in host_vars), and run `clear-pihole-cache.yml`.

Then put the drain policy back, as at the end of Method A.

### 3. Check it

Same as Method A step 4, plus:

- The new CNPG instance finishes cloning (`kubectl -n nhl-odds get pods -l cnpg.io/cluster=nhl-odds-database -w`; about 35 min).
- Longhorn rebuilds finish. A replica `running` without `healthyAt` is still rebuilding; about 1 h for the bigger volumes.
- The next night's `db-backup-node0X` Job completes, and the backup Pi's 04:00 pull works.

## After any swap

- Run `sudo smartctl -a /dev/nvme0` once on the new drive and keep the output with the swap date. It's the baseline for written TB, power cycles and error-log counts.
- Update the TBW ratings in the **Written** panel's description (`generate-dashboards.py` in ansible-setup) if the model changed.
