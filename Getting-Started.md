# Getting started

Run the whole stack and an example application on your own machine, in about 5 minutes (plus the first image download).

## Requirements

- Docker with Compose: Docker Desktop or OrbStack on Mac, Docker Desktop on Windows, Docker Engine on Linux.

## 1. Install the CLI

```bash
curl -fsSL https://raw.githubusercontent.com/root-lr/observaboard/main/install.sh | sh
observa version
```

The script downloads the binary for your system from the [latest release](https://github.com/root-lr/observaboard/releases/latest) and checks its SHA-256 checksum. Options: `OBSERVA_VERSION=v0.1.0` to pin a version, `INSTALL_DIR=~/.local/bin` to install elsewhere.

On Windows, download `observa-windows-amd64.exe` from the release page.

From source (Go 1.24+): `git clone https://github.com/root-lr/observaboard && cd observaboard && make build`, then use `bin/observa`.

## 2. Start everything

```bash
observa up --all-in-one --with-example
```

This starts, on your machine:

- the **central**: Grafana, Prometheus, Loki, Tempo, Alertmanager, behind Caddy;
- the **agent**;
- an **example Django shop** (PostgreSQL, Redis, Celery worker) with a traffic generator, already instrumented.

The first run downloads the images and can take several minutes. If the download fails on a network timeout, run the same command again: finished layers are kept.

## 3. Look at the data

| | |
| --- | --- |
| Grafana | http://localhost:3000, user `admin`, password in `~/.observa/local/central/.env` |
| Runbooks | http://localhost:3000/runbooks/ |
| Example shop | http://localhost:8000 |

Dashboards fill up after 1 to 2 minutes. Start with **Overview**, then open **HTTP** and **Celery**.

## 4. Break something

See [[Incident playground|Incident-Playground]].

## 5. Stop

```bash
observa down --all-in-one            # keeps the data
observa down --all-in-one --volumes  # deletes the data too
```

## Next

- Monitor your servers: [[Server installation|Server-Installation]]
- Monitor your own project: [[Monitoring a project|Monitoring-a-Project]]
