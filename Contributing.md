# Contributing

## Set up

Requirements: Go 1.24+, Docker.

```bash
git clone https://github.com/root-lr/observaboard && cd observaboard
make build      # bin/observa
make test       # go vet + Go tests
```

The code layout is described in [docs/development.md](https://github.com/root-lr/observaboard/blob/main/docs/development.md).

## Tests

| Command | What it checks | Needs |
| --- | --- | --- |
| `make test` | Go tests, including full CLI flows in `--dry-run` | Go |
| `make test-rules` | alert rules with `promtool test rules` | Docker or promtool |
| `make test-configs` | every generated configuration with the component's official binary | Docker |
| `make e2e` | real stack + example shop + simulated failure | Docker, about 15 min |

CI runs all four on every push to `main` and on every pull request.

## Workflow

1. Open an issue to discuss anything bigger than a fix.
2. Branch from `main`, keep pull requests focused.
3. A change to a generated configuration (`assets/`) must pass `make test-configs`, and ideally `make e2e`.
4. A new alert needs a runbook in `assets/runbooks/` and a `promtool` test case in `tests/rules/`.
5. Code, comments and documentation are in English.

## Adding a preset

See [Writing a preset](https://github.com/root-lr/observaboard/blob/main/docs/presets.md#writing-a-preset).

## Bumping a component version

Change [internal/version/version.go](https://github.com/root-lr/observaboard/blob/main/internal/version/version.go) and the matching image in the `Makefile`, then get a green end-to-end run. New major versions of Alloy, Prometheus or Grafana regularly change defaults: check the changelogs.

## Releasing

1. Add a section for the new version at the top of [CHANGELOG.md](https://github.com/root-lr/observaboard/blob/main/CHANGELOG.md).
2. Make sure CI is green on `main`.
3. `git tag -a vX.Y.Z -m "ObservaBoard X.Y.Z" && git push origin vX.Y.Z`

The release workflow builds the binaries, computes the checksums and publishes the GitHub release with the changelog section as notes.
