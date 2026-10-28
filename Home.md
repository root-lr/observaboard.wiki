# ObservaBoard

**Self-hosted monitoring for your Docker applications in one command.** ObservaBoard installs and configures Grafana, Prometheus, Loki, Tempo and Alertmanager, detects each project's stack (Django, FastAPI, Celery, PostgreSQL, Redis…), instruments it with OpenTelemetry without touching the code, and generates matching dashboards, alerts and runbooks.

![Architecture: an agent on each server pushes metrics, logs and traces over HTTPS to the central](https://raw.githubusercontent.com/root-lr/observaboard/main/docs/images/architecture.svg)

## Current status

**v0.1.0** (2026-10-28): first public release. CLI binaries for Linux, macOS and Windows. Continuous integration runs the full stack end to end on every push. See [[Project status|Project-Status]].

## Start here

| I want to… | Page |
| --- | --- |
| Try it on my machine in 5 minutes | [[Getting started|Getting-Started]] |
| Monitor my servers in production | [[Server installation|Server-Installation]] |
| Monitor one of my projects | [[Monitoring a project|Monitoring-a-Project]] |
| Practice incident response | [[Incident playground|Incident-Playground]] |
| Fix something that does not work | [[Troubleshooting]] |
| Know what is coming next | [[Roadmap]] |
| Contribute | [[Contributing]] |

## What it does

- **One central** (a small dedicated VPS): storage, dashboards, alerting, automatic HTTPS.
- **One agent per server** (Grafana Alloy): pushes host metrics, container metrics, logs, traces and database metrics. No inbound port to open on your servers.
- **Per project:** `observa init` reads your `docker-compose.yml` and dependencies, picks a preset per service and generates an override. Your original compose file is never modified.
- **Generated for you:** 7 dashboards, 14 alerts each with a runbook, thresholds per project, routing per severity to email, Slack, Telegram or a webhook.

## Reference documentation

The reference documentation lives in the repository, next to the code it describes:

- [Architecture](https://github.com/root-lr/observaboard/blob/main/docs/architecture.md): components, data flow, labels
- [observa.yaml](https://github.com/root-lr/observaboard/blob/main/docs/observa-yaml.md) and [central.yaml](https://github.com/root-lr/observaboard/blob/main/docs/central-yaml.md): configuration reference
- [Presets and languages](https://github.com/root-lr/observaboard/blob/main/docs/presets.md)
- [Security](https://github.com/root-lr/observaboard/blob/main/docs/security.md)
- [Mac and Windows](https://github.com/root-lr/observaboard/blob/main/docs/mac-windows.md)
- [Development](https://github.com/root-lr/observaboard/blob/main/docs/development.md)

## License

MIT. Deployed components keep their own licenses (Grafana, Loki, Tempo: AGPL-3.0; Prometheus, Alertmanager, Caddy, Alloy: Apache-2.0). Details in [THIRD_PARTY_LICENSES.md](https://github.com/root-lr/observaboard/blob/main/THIRD_PARTY_LICENSES.md).
