# Incident playground

The example shop can simulate failures, so you can practice reading dashboards, following runbooks and receiving alerts before a real incident.

Start it with `observa up --all-in-one --with-example` ([[Getting started|Getting-Started]]).

## Trigger a failure

```bash
docker compose --project-directory ~/.observa/local/example exec web python manage.py chaos errors
```

| Mode | What happens | What to look at |
| --- | --- | --- |
| `errors` | 30% of calls to `/api/products/` return a 500 | **HTTP** dashboard, then the `ObservaHighErrorRate` alert |
| `latency` | +1.5 s on product pages and orders | p95 latency on **HTTP**, then `ObservaHighLatency` |
| `dependency` | the external payment service stops responding | slow and failing orders; the trace shows where time goes |
| `tasks` | Celery confirmation-sending tasks fail | **Celery** dashboard, then `ObservaCeleryTaskFailures` |

Options:

- `--minutes 5`: duration, from 1 to 120 (default 10).
- `chaos status`: show active failures and time left.
- `chaos reset`: stop every failure.

## A suggested exercise

1. Ask someone else to trigger a mode without telling you which one.
2. Start from the **Overview** dashboard and find the affected service.
3. Open a slow or failed trace in Tempo, then the matching logs in Loki.
4. When the alert fires, follow the link to its runbook and apply it.
5. `chaos reset`, and check that the alert resolves.

Alerts fire after a few minutes, not instantly: thresholds must hold for several minutes to avoid false alarms.
