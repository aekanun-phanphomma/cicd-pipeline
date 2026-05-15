# Helm Deploy Pipeline

This Jenkins pipeline deploys one local wrapper chart from the `kubernetes` folder with:

```text
helm upgrade --install
```

It is designed for charts like:

- `kubernetes/argocd`
- `kubernetes/nginx-ingress`
- `kubernetes/cert-manager`
- `kubernetes/aws-load-balancer-controller`
- `kubernetes/agic/helmchart`

## Chart Detection

The pipeline resolves the chart path in this order:

1. `kubernetes/<SERVICE_NAME>/<CHART_SUBDIR>` when `CHART_SUBDIR` is provided.
2. `kubernetes/<SERVICE_NAME>` when it contains `Chart.yaml`.
3. `kubernetes/<SERVICE_NAME>/helmchart` when it contains `Chart.yaml`.

This supports `agic`, which stores the chart under `helmchart`.

## Main Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `SERVICE_NAME` | `argocd` | Folder name under `KUBERNETES_ROOT`. |
| `CHART_SUBDIR` | empty | Optional chart folder inside service folder, for example `helmchart`. |
| `RELEASE_NAME` | empty | Helm release name. Empty means use `SERVICE_NAME`. |
| `NAMESPACE` | `default` | Helm release namespace. |
| `AUTH_METHOD` | `kubeconfig` | One of `kubeconfig`, `aws-eks`, `azure-aks`, `current-context`. |
| `KUBE_CONTEXT` | empty | Optional kube context after kubeconfig is loaded. |
| `VALUES_FILE` | empty | Optional values file path. Empty means use chart `values.yaml` if present. |
| `EXTRA_HELM_ARGS` | empty | Extra Helm flags such as `--set image.tag=1.2.3`. |
| `DRY_RUN` | `true` | Runs render and server dry-run only. |
| `VALIDATE_ONLY` | `false` | Stops after validation. |
| `REQUIRE_APPROVAL` | `true` | Requires manual approval before real deploy. |

## Flow

```mermaid
flowchart TD
    A[Start build] --> B[Checkout]
    B --> C[Resolve local chart path]
    C --> D[Configure kubeconfig]
    D --> E[helm dependency update]
    E --> F[helm lint]
    F --> G[helm template]
    G --> H[kubectl validate rendered YAML]
    H --> I[helm server dry-run]
    I --> J{DRY_RUN or VALIDATE_ONLY?}
    J -->|Yes| K[Archive rendered.yaml and finish]
    J -->|No| L[Manual approval]
    L --> M[helm upgrade --install --atomic]
    M --> N[helm status and kubectl verify]
```

## Example: Validate Argo CD

```text
SERVICE_NAME=argocd
NAMESPACE=argocd
DRY_RUN=true
```

## Example: Deploy AGIC

```text
SERVICE_NAME=agic
CHART_SUBDIR=helmchart
RELEASE_NAME=agic
NAMESPACE=kube-system
DRY_RUN=false
REQUIRE_APPROVAL=true
```

## Example: Deploy NGINX Ingress With Overrides

```text
SERVICE_NAME=nginx-ingress
RELEASE_NAME=ingress-nginx
NAMESPACE=ingress-nginx
EXTRA_HELM_ARGS=--set controller.replicaCount=2
DRY_RUN=false
```

## Notes

- `helm dependency update` downloads chart dependencies declared in each wrapper `Chart.yaml`.
- A real deploy uses `--atomic`, so Helm rolls back automatically if the upgrade fails.
- `rendered.yaml` is archived after each run for review and troubleshooting.
