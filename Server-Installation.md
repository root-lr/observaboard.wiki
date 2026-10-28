# Server installation

## Choose a layout

| Layout | When | Commands |
| --- | --- | --- |
| **Single server** | one machine runs both your apps and the monitoring | `observa up --all-in-one` |
| **Central + agents** | several servers, or you want monitoring to survive an app server outage | `observa central install` once, `observa agent install` on each server |

Central + agents is the recommended production layout: the central keeps alerting when an app server goes down.

## Requirements

- **Central:** a dedicated Linux server with 2 vCPU, 4 GB RAM and 50 GB disk (default retention periods). Ports 80 and 443 open. A domain name pointing to its IP is recommended.
- **Each monitored server:** Linux with Docker and Compose. No inbound port needed: the agent pushes to the central.
- **Everywhere:** the `observa` CLI:
  ```bash
  curl -fsSL https://raw.githubusercontent.com/root-lr/observaboard/main/install.sh | sh
  ```

## 1. Install the central

```bash
sudo observa central install --domain observa.example.com --email you@example.com
```

The command prints the **Grafana password** and the **first agent's token**. They are shown only once: store them in your password manager. The HTTPS certificate comes from Let's Encrypt automatically.

**Without a domain name:**

```bash
sudo observa central install --ip 203.0.113.10
observa central ca > central-ca.crt   # copy this file to every agent
```

Caddy then issues an internal certificate, and agents need `--ca-file central-ca.crt`.

## 2. Configure notifications

Edit `/opt/observa/central/central.yaml` (email, Slack, Telegram, webhook; see the [reference](https://github.com/root-lr/observaboard/blob/main/docs/central-yaml.md)), then:

```bash
sudo observa central reload
sudo observa alert test   # a test notification must arrive
```

## 3. Install an agent on each server

On the central, one token per server:

```bash
sudo observa token create srv-a
```

On the server, put the token in a file so it does not stay in the shell history:

```bash
sudo observa agent install --central https://observa.example.com --token-file token.txt
rm token.txt
sudo observa doctor
```

The agent immediately monitors the host and every container labeled `observa.enable=true`. Then add your projects: [[Monitoring a project|Monitoring-a-Project]].

## Day-to-day operations

| Task | Command |
| --- | --- |
| Status | `observa central status` · `observa agent status` |
| Health check | `observa doctor` |
| Upgrade the central to the CLI's pinned versions | `sudo observa central upgrade` |
| Apply a changed `central.yaml` | `sudo observa central reload` |
| List / revoke agent tokens | `sudo observa token list` · `sudo observa token revoke srv-a` |
| Agent secrets (database access) | `sudo observa agent env set NAME=value` |

Every command accepts `--dry-run` to print the Docker commands without running them.

## Security notes

- Each agent has its own token. Revoke it if a server is compromised.
- The agent container is privileged and reads the Docker socket (cAdvisor requirement).
- Secrets live in `.env` files with mode 0600, never in `observa.yaml`.

Details: [docs/security.md](https://github.com/root-lr/observaboard/blob/main/docs/security.md).
