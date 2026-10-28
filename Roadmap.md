# Roadmap

## V1: done (v0.1.0)

Command-line install and configuration of the full stack, multi-project and multi-server, with automatic detection, zero-code instrumentation, dashboards, alerts and runbooks.

## V2: manage everything from the central

Goal: "one-click integration" becomes literal, with no SSH to the servers.

| # | Workstream | What it brings |
| --- | --- | --- |
| 1 | **Central API and registry** | an `observa-api` service on the central; projects, channels and tokens stored in one registry instead of YAML files |
| 2 | **Remote agent configuration** | agents fetch their configuration from the central (Alloy `remotecfg`); `observa apply` stays as an offline mode |
| 3 | **Web interface** | "Add a server" (single-use token) and "Add a service" wizards, from containers discovered by the agent |
| 4 | **Multi-tenancy** | one organization per team: tokens attached to an organization, Loki tenants, Grafana organizations |
| 5 | **More languages** | Java (`-javaagent` without changing the command), PHP, .NET, Ruby detection and instrumentation |
| 6 | **New presets** | NestJS, Express, Next.js, Nginx, MySQL, RabbitMQ, MongoDB |
| 7 | **Frontend monitoring (RUM)** | Web Vitals and browser errors through the agent's Faro receiver |
| 8 | **Non-container applications** | `observa attach --process`, journald logs |
| 9 | **Incident playground** | `observa playground`: memory leak, queue saturation and more simulated failures |
| 10 | **SLOs** | generated multi-window burn-rate alerts |
| 11 | **Correlation** | exemplars: jump from a latency spike to the trace that caused it |

The order above is the suggested implementation order. Mapping to the code: [docs/v2.md](https://github.com/root-lr/observaboard/blob/main/docs/v2.md).

## V1 debt to pay along the way

- One dashboard folder per project, generated from the registry.
- Configurable list of Celery queues.
- Tell an intentional removal from a failure (today "service down" and "silent agent" keep firing for 24 h after a removal).
- `observa agent rotate-token`.
- Masking of sensitive patterns (tokens, emails, card numbers) in logs, in the agent.

## Out of scope

Kubernetes, serverless and mobile.

Want to help with one of these? See [[Contributing]] and open an issue first to discuss the design.
