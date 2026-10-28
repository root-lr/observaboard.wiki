# Troubleshooting

Always start with:

```bash
observa doctor
```

It checks Docker, the agent, the connection and token to the central, every central component, alert rules, Alertmanager configuration, incoming data and your `observa.yaml`.

## Installation

**`TLS handshake timeout` or `failed to copy` while pulling images**
A network problem between Docker and the registry, not an ObservaBoard bug. Run the same command again: downloaded layers are kept. On a slow connection, lower the parallel downloads in the Docker Engine settings (`"max-concurrent-downloads": 2`). A VPN or proxy is a frequent cause.

**`install.sh`: download fails with 404**
Check the version with `OBSERVA_VERSION=v0.1.0` and that your system is supported (Linux or macOS, amd64 or arm64).

## Agent

**`observa-agent` keeps restarting**
Read the error at the end of its logs:
```bash
docker logs --tail 30 observa-agent
```
The log points at the faulty line of `config.alloy`. If you use a CLI build older than v0.1.0, upgrade the CLI and run `observa agent reload`.

**`doctor` says "No agent is sending data"**
- Check that the token is accepted (`doctor` tests it) and that the central URL is reachable from the server.
- With `--ip`, check that the agent was installed with `--ca-file`.
- Builds older than v0.1.0 sent metrics under the wrong `job` label: upgrade the CLI and reload the agent.

**Containers are not monitored**
Only containers labeled `observa.enable=true` are. Use the generated override, or `observa attach <container>` for a container you cannot restart.

## Mac and Windows

- **Host metrics** are those of Docker's Linux VM, not of your computer. That is expected.
- **Per-container CPU and memory** can be missing under OrbStack or Docker Desktop: cAdvisor cannot always reach the container runtime inside the VM. Logs, traces and HTTP metrics still work. Everything works on a Linux server.
- **eBPF** depends on the VM kernel. Prefer OpenTelemetry instrumentation, or test eBPF in a real Linux VM.

More: [docs/mac-windows.md](https://github.com/root-lr/observaboard/blob/main/docs/mac-windows.md).

## Alerts

**No notification arrives**
`observa doctor` warns when no default channel is configured. Edit `central.yaml`, run `observa central reload`, then `observa alert test`.

**An alert keeps firing after I removed a service**
"Service down" and "silent agent" stay active for 24 hours after an intentional removal (V1 limitation). Silence them in Alertmanager in the meantime.

## Still stuck?

Open an [issue](https://github.com/root-lr/observaboard/issues/new) with the output of `observa doctor`, `observa version` and the relevant container logs. **Remove tokens and passwords before posting.**
