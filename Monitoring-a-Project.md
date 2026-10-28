# Monitoring a project

## 1. Generate the configuration

In the project's repository, on your machine or on the server:

```bash
observa init
```

`init` reads `docker-compose.yml` and the dependencies (`requirements.txt`, `pyproject.toml`, `package.json`, Dockerfile), suggests a preset for each service, then generates:

| File | Purpose | Commit it? |
| --- | --- | --- |
| `observa.yaml` | project description: services, presets, thresholds, notification channels | yes |
| `docker-compose.observa.yml` | Compose override: labels, `observa` network, OpenTelemetry variables, instrumented command | yes |
| `Dockerfile.observa` | derived image that adds the OpenTelemetry SDK (Python or Node.js) | yes |

Your original `docker-compose.yml` is never modified.

## 2. Deploy

On the server:

```bash
observa apply
docker compose -f docker-compose.yml -f docker-compose.observa.yml up -d --build
observa doctor
```

`observa init` prints the exact command for your project. If you have a `docker-compose.override.yml`, include it too: Compose ignores it as soon as `-f` is passed.

## Monitoring levels

| Level | What you do | What you get |
| --- | --- | --- |
| **1 · no app change** | add the `observa.enable=true` label | centralized logs, CPU, memory, network, restarts, availability |
| **1 · eBPF** (Linux 5.8+) | `instrumentation: ebpf` and the port | HTTP traces and metrics, whatever the language |
| **2 · modified startup** | apply the generated override | detailed traces (views, SQL, outgoing calls, Redis, Celery), HTTP metrics per route |

## Available presets

`django`, `fastapi`, `celery`, `postgres`, `redis`, `generic`. List them with `observa preset list`, details with `observa preset show django`. See [presets](https://github.com/root-lr/observaboard/blob/main/docs/presets.md).

## Special cases

- **Containers without Compose:** `observa init --runtime docker --service api=django --service db=postgres`
- **A running container you cannot restart:** `observa attach <container> --project p --preset generic`
- **Database metrics:** store the connection string as an agent secret with `observa agent env set`, never in `observa.yaml`.

## Tuning alerts

Thresholds and notification channels are set per service in `observa.yaml` ([reference](https://github.com/root-lr/observaboard/blob/main/docs/observa-yaml.md)). Run `observa validate` in CI, and `observa apply` on the server after each change.
