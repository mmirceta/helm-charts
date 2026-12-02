# whoami

Helm chart for [traefik/whoami](https://github.com/traefik/whoami): a tiny HTTP server that echoes the request (headers, client IP, pod hostname). Useful for testing ingress and Gateway API routing.

## Install

```bash
helm repo add mmirceta https://mmirceta.github.io/helm-charts
helm repo update
helm install whoami mmirceta/whoami -n whoami --create-namespace
```

## Expose through a Gateway (Gateway API)

```yaml
# my-values.yaml
httpRoute:
  enabled: true
  parentRefs:
    - name: gateway
      namespace: nginx-gateway
  hostnames:
    - whoami.example.com
```

```bash
helm upgrade --install whoami mmirceta/whoami -n whoami --create-namespace -f my-values.yaml
```

## Values

| Key | Default | Description |
|---|---|---|
| `replicaCount` | `1` | Number of pods |
| `image.repository` | `traefik/whoami` | Image |
| `image.tag` | `""` | Defaults to the chart `appVersion` |
| `containerPort` | `80` | Port whoami listens on |
| `service.type` | `ClusterIP` | Service type |
| `service.port` | `80` | Service port |
| `httpRoute.enabled` | `false` | Create a Gateway API HTTPRoute |
| `httpRoute.parentRefs` | `[]` | Gateway(s) to attach to (required when enabled) |
| `httpRoute.hostnames` | `[]` | Hostnames to match |
| `httpRoute.path` | `/` | Path to match |
| `resources` | 5m/16Mi requests, 50m/32Mi limits | Container resources |
| `nodeSelector`, `tolerations`, `affinity` | empty | Pod scheduling |

## Test

```bash
helm test whoami -n whoami
```
