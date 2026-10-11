
Every container is rebuilt weekly (Sundays 08:00 UTC) to pick up base-image patches, as well as on pushes to `main`. A Trivy [security scan](https://github.com/cole-titze/nhl-odds/blob/main/.github/workflows/security-scan.yml) of the published images runs two hours later (Sundays 10:00 UTC). The Kubernetes deployment then picks up new images automatically: a nightly `nightly-image-updater` CronJob (04:00 America/Chicago) rolling-restarts the `nhl-odds` deployments.

The cluster nodes' OS is patched nightly by the [ansible-setup](https://github.com/cole-titze/ansible-setup) node-maintenance cron. Workers run `apt-get full-upgrade` at 01:15 and 01:30 America/Chicago and never reboot themselves. When a kernel update needs a reboot, [kured](https://kured.dev) drains and reboots one worker at a time between 02:00 and 02:55, and the CNPG database fails over to the other node. The control-plane node upgrades and reboots itself at 03:30.

Maintenance skills live in [claude-skills](https://github.com/cole-titze/claude-skills). That repo is private, but the descriptions below give the gist of what each one does:

| Skill | Purpose |
|---|---|
| [`update-cluster`](https://github.com/cole-titze/claude-skills/tree/main/update-cluster) | Rolling-restart deployments to pull the latest images |
| [`k8s-major-upgrade`](https://github.com/cole-titze/claude-skills/tree/main/k8s-major-upgrade) | Check for and apply cluster upgrades (K3s, Helm charts, CNPG, pinned images) |
| [`nhl-odds-security`](https://github.com/cole-titze/claude-skills/tree/main/nhl-odds-security) | Assess the security scan results and audit code and CI |
| [`nhl-db-healthcheck`](https://github.com/cole-titze/claude-skills/tree/main/nhl-db-healthcheck) | Spot-check the database against the live NHL API |
| [`nhl-error-triage`](https://github.com/cole-titze/claude-skills/tree/main/nhl-error-triage) | Triage the ErrorLog table and propose fixes |
| [`nhl-new-experiment`](https://github.com/cole-titze/claude-skills/tree/main/nhl-new-experiment) | Design and evaluate a new prediction model experiment |
| [`code-format-nhl`](https://github.com/cole-titze/claude-skills/tree/main/code-format-nhl) | Run all formatters (dotnet, Prettier, ruff) before committing |
