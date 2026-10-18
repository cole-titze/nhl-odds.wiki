# Runbooks

What to do when a homelab alert fires. Each alert's `runbook_url` links to its section here.

- **Alerts:** `prometheus.kubecluster/alerts`. `warning` and `critical` also go to the phone, once Alertmanager's SMTP works. The text only carries the alert's summary, not this link.
- **SLOs:** the **SLOs** dashboard (`grafana.kubecluster/d/homelab-slos`) shows each error budget, the burn rates and how long since each scheduled job last succeeded.
- **Logs:** Grafana → Explore → **Loki**, e.g. `{namespace="nhl-odds", container="webapi"}` or `{job="journal", node="node02", unit="k3s-agent.service"}`. Loki keeps 14 days, including the nodes' journals, which live in RAM and are otherwise gone after a reboot.
- **Web UIs** (`*.kubecluster`: prometheus, grafana, longhorn) are served by Traefik on every node. Where those names don't resolve, use `curl --resolve <name>:443:10.42.0.21`, or a hosts entry.
- **Rules:** `ansible-setup/raspberry-pi-playbooks/cluster/kubernetes/prometheus/` (`prometheus.yml` and `slo-rules.yml`; the latter has promtool tests).

## SLOs

Both use a 28-day window. Prometheus keeps 30 days.

| SLO | Target | Budget | Measured by |
|---|---|---|---|
| Site availability | 99.5% | ~3.4 h of failed probes | blackbox probe of `https://nhl.half-built.com/` once a minute |
| API good requests | 99% | 1% of requests | public webapi requests (not Admin, not MCP) that are non-5xx **and** under 512 ms |

A burn rate of 1 spends the budget in exactly 28 days. 6 sustained for 6 h, or 14.4 for 1 h, means something is actually wrong. The API alerts also need 50+ requests in the last hour, so a few slow calls overnight can't page.

Known spenders that aren't outages:

- **Ad hoc heavy or stress load tests.** These count against the API SLO. The weekly light run (Sun 00:30) doesn't.
- **Planned downtime.** The 2026-10-17 cluster rebuild is inside the window until about 2026-11-14, so site budget reads overspent until then.

## NhlOddsSiteDown

The public site failed the probe for 5 straight minutes.

1. Is it only the public path? Check the LAN route from the Mac (`.kubecluster` names don't resolve there, so go through any node's IP):

   ```
   curl -sk --resolve nhl-odds.kubecluster:443:10.42.0.21 -o /dev/null -w '%{http_code}\n' https://nhl-odds.kubecluster/
   ```

   Then:

   - LAN works but public fails → it's Cloudflare or the tunnel. Check `kubectl get pods -n nhl-odds -l app=cloudflared` and `kubectl logs -n nhl-odds deploy/cloudflared --tail=50`.
   - Both fail → it's the app.
2. App: `kubectl get pods -n nhl-odds` and `kubectl get events -n nhl-odds --sort-by=.lastTimestamp | tail -20`. The frontend serves `/healthz` and proxies `/api` to the webapi, so a down webapi breaks pages too.
3. Did a deploy just land? The nightly updater moves images at 04:00. Run `raspberry-pi-playbooks/utilities/scripts/image-pin.sh status` (in ansible-setup).
   - A `.previous` entry from today points at the last build. `image-pin.sh rollback nhl-odds-frontend` (or `nhl-odds-webapi`) switches back now and holds that pin.
   - Fix forward, then `image-pin.sh release <name>`.
4. Nodes: if several pods are Pending or Unknown, see [NodeDown](#nodedown).
5. Logs: `{namespace="nhl-odds"} |~ "(?i)error|exception"` in Loki.

## NhlOddsAvailabilityBurn

Probes keep failing on and off (6h burn 6×+), without 5 straight minutes down. The slow-burn variant (3 days at 1×) only shows on the dashboard.

- Probe timeouts usually come from slow SSR. Check the probe duration on NHL Stack Health, frontend pod restarts (`kubectl get pods -n nhl-odds -l app=nhl-odds-frontend`), and node CPU and temperature (Homelab Nodes, `/pi-temps`).
- Then follow [NhlOddsSiteDown](#nhloddssitedown) steps 2–5.

## NhlOddsApiBurn

Covers NhlOddsApiFastBurn (critical: 14%+ of public API requests bad for 1 h) and NhlOddsApiBurn (warning: 6%+ for 6 h). Bad means a 5xx or slower than 512 ms.

1. Is a load test running? `kubectl get jobs -n nhl-odds | grep load-test`. If it's a heavy or stress run, the burn is expected.
2. Which endpoint? In Prometheus: `sum by (endpoint, code) (rate(http_request_duration_seconds_count{job="nhl-odds/nhl-odds-webapi"}[30m]))`, and p99 by endpoint from the `_bucket` series.
3. 5xx errors: webapi logs in Loki, `{namespace="nhl-odds", container="webapi"} |~ "(?i)fail|exception"`. Database errors there → see [NhlOddsDatabaseNoPrimary](#nhloddsdatabasenoprimary).
4. Slow but no errors: is the DB busy (a backfill or `CleanAll` running, `kubectl get jobs -n nhl-odds`)? Are webapi pods CPU-throttled or restarting?
5. After a deploy: `image-pin.sh rollback nhl-odds-webapi`, as in NhlOddsSiteDown step 3.

## NodeDown

A node has been NotReady for 10+ minutes. kured reboots workers 2:00–2:55 CT, each for about 2 minutes, and those don't reach 10 minutes.

1. `kubectl get nodes`. Ping it (node01 .20, node02 .21, node03 .22, node04 .2) and try SSH (`ssh -i ~/.ssh/<node> pi@<ip>`).
2. Not answering: power-cycle it. Then check its journal for why it went down (Loki: `{job="journal", node="<node>"}`, from before it went down).
3. node04 also runs primary DNS/DHCP on the host. If it's down, the backup Pi (.3) takes over DHCP after 3 missed pings. Its log is `/var/log/pihole-failover.log` on the backup Pi.
4. node01 is the control plane. Running pods keep serving, but `kubectl`, CronJobs and the Admin page's job starts stop until it's back.
5. Once it's Ready: if it was cordoned, `kubectl uncordon <node>`. Longhorn rebuilds its replicas ([LonghornVolumeDegraded](#longhornvolumedegraded)), and CNPG catches its instance up.
6. Dead SSD → [Replacing a node SSD](Replacing-a-Node-SSD).

## NhlOddsDatabaseNoPrimary

No CNPG instance reports as primary. The webapi and every job writing to the DB fail.

1. `kubectl get cluster -n nhl-odds nhl-odds-database` (healthy shows `Cluster in healthy state`) and `kubectl get pods -n nhl-odds -l cnpg.io/cluster=nhl-odds-database -o wide`.
2. Operator: `kubectl logs -n cnpg-system deploy/cnpg-controller-manager --tail=100`.
3. The DB volumes have **1 Longhorn replica**, so each instance's data lives only on its node. An instance stuck Pending usually means its node is down → [NodeDown](#nodedown). CNPG promotes a replica from a node that's up.
4. If all instances are lost: restore from the nightly dump. Dumps are in `/home/pi/backups/nhl-odds` on node02–04, on the backup Pi, and in iCloud.
   - Put one at `~/source/ansible-files/backups/nhl-odds/nhl.dump`, then run the nhl-odds playbook (`-t nhl-odds`). It restores only into an **empty** database, via a Job on node03.
   - 11 GB took about 90 minutes on 2026-10-17.

## NhlOddsDatabaseInstanceDown

Fewer than 3 instances for 20+ minutes. Still serving: the primary is fine, and the replicas are down.

- `kubectl get pods -n nhl-odds -l cnpg.io/cluster=nhl-odds-database -o wide`. Pending → its node is down or drained. Its volume can only attach on that node.
- Drains are allowed (Longhorn `allow-if-replica-is-stopped`). The instance comes back after `kubectl uncordon`.
- CrashLoop → `kubectl logs -n nhl-odds <pod>`. A replica can be re-cloned by deleting its pod and PVC; CNPG rebuilds it (about 35 min over 100 Mb). Untested here: try it on a replica, never the primary (`kubectl get cluster -n nhl-odds nhl-odds-database -o jsonpath='{.status.currentPrimary}'`).

## LonghornVolumeFaulted

A volume has no healthy replica, and the pod using it can't start.

- Longhorn UI: `longhorn.kubecluster`, or `kubectl get volumes.longhorn.io -n longhorn-system`.
- Usually the node holding its only replica is down (CNPG volumes have 1 replica) → [NodeDown](#nodedown). Once the node is back, the volume returns.
- If the replica's disk is gone, see the DB restore in [NhlOddsDatabaseNoPrimary](#nhloddsdatabasenoprimary) step 4.

## LonghornVolumeDegraded

Fewer healthy replicas than configured for over an hour. Normal for a while after a drain or reboot while copies rebuild over the 100 Mb links.

- Check rebuild progress in the Longhorn UI. Stuck for hours: check that the target node is schedulable and has disk space.

## DailyJobLate

A daily CronJob hasn't succeeded in 25.5 h: the predictor, NhlAdd, next-day odds/Kalshi, a DB or Grafana backup, or the nightly image updater.

1. `kubectl get jobs -n nhl-odds --sort-by=.metadata.creationTimestamp | tail`. Was it scheduled at all? If not, check node01 ([NodeDown](#nodedown)) and that the CronJob isn't suspended.
2. Read its last run: `kubectl logs -n nhl-odds job/<job>`, or Loki `{namespace="nhl-odds", pod=~"<cronjob>-.*"}` (works after the pod is gone).
3. Data jobs also log to the DB's `ErrorLog` table (`/nhl-error-triage`).
4. Re-run: `kubectl create job -n nhl-odds <cronjob>-manual-$(date +%s) --from=cronjob/<cronjob>`, or start it from the Admin page.

## CronJobFailing

A CronJob's latest scheduled run hasn't succeeded for 2+ hours: failed, stuck or still retrying.

- Same steps as [DailyJobLate](#dailyjoblate).
- **nightly-image-updater**: prod stays on yesterday's builds until it succeeds.
  - Its log has one line per pin: `kubectl logs -n cluster-maintenance job/<job>`.
  - `lookup ... failed` means ghcr.io wasn't reachable, or the image has no `:prod` tag.
  - Re-run: `kubectl create job -n cluster-maintenance updater-manual-$(date +%s) --from=cronjob/nightly-image-updater`.
  - Pinned images don't change if it fails, so this is only urgent if a fix is waiting.
- **closing-odds** and **lineup-snapshot** run every 5 and 30 minutes. 2 h of failures usually means the Odds API key, its credits, or the NHL API.

## Rolling back a deploy

The cluster runs every app image by digest (ConfigMap `cluster-maintenance/image-pins`). The nightly updater moves each pin to the image's `:prod` tag, which CI moves only after tests, checks and a smoke test pass. From ansible-setup:

```
raspberry-pi-playbooks/utilities/scripts/image-pin.sh status
raspberry-pi-playbooks/utilities/scripts/image-pin.sh rollback nhl-odds-webapi    # previous build, held
raspberry-pi-playbooks/utilities/scripts/image-pin.sh set nhl-odds-webapi 0f1c2bb # a commit's build, held
raspberry-pi-playbooks/utilities/scripts/image-pin.sh release nhl-odds-webapi     # back to following :prod at 04:00
```

`rollback` and `set` apply right away. A held pin stays put until `release`.

## UpsBatteryReplace

The UPS battery is 30 months old (date-based; the UPS has no data port). Replace it, set `ups_battery_installed` in `prometheus/prometheus.yml` to the swap date, and re-run `-t prometheus`.

## SmartCTL alerts

See [Replacing a node SSD](Replacing-a-Node-SSD).
