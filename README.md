# helm-charts

Public Helm charts, published to GitHub Pages with [chart-releaser](https://github.com/helm/chart-releaser-action).

## Usage

```bash
helm repo add mmirceta https://mmirceta.github.io/helm-charts
helm repo update
helm search repo mmirceta
```

## Charts

| Chart | Description |
|---|---|
| [whoami](charts/whoami) | traefik/whoami echo server, with optional Gateway API HTTPRoute |

## Releasing

1. Change a chart under `charts/<name>/` and bump `version` in its `Chart.yaml`.
2. Merge to `main`.
3. The `Release Charts` workflow creates a GitHub Release `<name>-<version>` with the packaged chart and updates `index.yaml` on the `gh-pages` branch.

A chart whose version already exists is skipped, so always bump the version.
