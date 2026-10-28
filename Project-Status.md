# Project status

_Last updated: 2026-10-28_

## Release

| | |
| --- | --- |
| Latest version | [v0.1.0](https://github.com/root-lr/observaboard/releases/tag/v0.1.0) |
| Stage | V1, first public release |
| Platforms | Linux (amd64, arm64), macOS (amd64, arm64), Windows (amd64) |
| CI | [![CI](https://github.com/root-lr/observaboard/actions/workflows/ci.yml/badge.svg)](https://github.com/root-lr/observaboard/actions/workflows/ci.yml) |

## What is covered by automated tests

Every push to `main` runs:

| Check | What it proves |
| --- | --- |
| Go tests | detection, generated override, rendering of every configuration, alerts ↔ runbooks ↔ presets consistency, CLI flows |
| `promtool test rules` | alert behavior: thresholds, routing, service down, silent agent, PostgreSQL, Celery |
| Config validation | every generated file accepted by the official binary at the pinned version (promtool, amtool, Caddy, Loki, Alloy, Compose) |
| End to end | real stack + example shop on Linux: host, container, PostgreSQL and Redis metrics, span metrics, logs in Loki, traces in Tempo, `observa doctor` clean |

## Feature status

| Area | Status |
| --- | --- |
| Central install (domain + Let's Encrypt, or IP + internal CA) | ✅ stable |
| Agent install, token per agent | ✅ stable |
| Presets: django, fastapi, celery, postgres, redis, generic | ✅ stable |
| OpenTelemetry zero-code instrumentation: Python, Node.js | ✅ stable |
| eBPF instrumentation (any language, Linux 5.8+) | 🟡 works, not guaranteed under Docker Desktop |
| Notifications: email, Slack, Telegram, webhook | ✅ stable |
| Mac / Windows (Docker Desktop, OrbStack) | 🟡 for trying it out: host metrics are the VM's, per-container metrics may be missing |
| Kubernetes, serverless | ❌ not planned for V1 or V2 |

## Pinned component versions

| Component | Version |
| --- | --- |
| Grafana | 13.3.0 |
| Prometheus | 3.15.1 |
| Alertmanager | 0.34.1 |
| Loki | 3.7.9 |
| Tempo | 3.1.1 |
| Caddy | 2.11 |
| Grafana Alloy | 1.21.2 |

Bumping a version means changing [internal/version/version.go](https://github.com/root-lr/observaboard/blob/main/internal/version/version.go) and getting a green end-to-end run.

## Known limitations

- HTTP metrics are computed from traces, so trace sampling must stay at 100% (the default; fine for low and medium traffic).
- Dashboards are shared across projects with a project/env/service filter. Per-project folders come in V2.
- The agent runs privileged (a cAdvisor requirement) and reads the Docker socket. See [security](https://github.com/root-lr/observaboard/blob/main/docs/security.md).
- Only the `celery` queue (Redis database 0) is monitored.
- Rotating an agent token requires reinstalling the agent.
