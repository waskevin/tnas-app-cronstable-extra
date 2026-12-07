# Cronstable for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/ptweezy/cronstable
- Image: `ghcr.io/ptweezy/cronstable:1.2.57-rebuild-20260926-36239005502-1-ubuntu`
- Container port: 8080
- The package includes a minimal `cronstable.yaml` with a dashboard listener;
  replace the sample job configuration as needed. The configuration mount is
  read-only and no Docker Socket, host network, privilege or host cron mount is
  used.
- Real NAS evidence: `publish/extra100-cronstable-runtime-20261203.json`
- Submission status: offline_only_not_submitted
- Feedback: please open a GitHub Issue with the app version, architecture, logs, and reproduction steps.
- App IDs: `cronstable-extra-tnas`, `cronstable-extra-tnas-arm64`
- Package version: `1.0.0`
