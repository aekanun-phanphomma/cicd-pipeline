# Kubernetes YAML Deploy Pipeline

This Jenkins pipeline applies plain Kubernetes YAML files from one service folder.

Example service folders:

- `kubernetes/namespaces`
- `kubernetes/coredns`
- `kubernetes/ip-masq`
- `kubernetes/storage-class`

## Main Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `SERVICE_NAME` | `namespaces` | Folder name under `KUBERNETES_ROOT`. |
| `NAMESPACE` | empty | Namespace passed to `kubectl apply -n`. Leave empty for cluster-scoped resources or manifests that already set `metadata.namespace`. |
| `AUTH_METHOD` | `kubeconfig` | One of `kubeconfig`, `aws-eks`, `azure-aks`, `current-context`. |
| `KUBE_CONTEXT` | empty | Optional kube context after kubeconfig is loaded. |
| `KUBERNETES_ROOT` | `kubernetes` | Root folder that contains service folders. |
| `MANIFEST_REPO_URL` | empty | Optional repo URL for Kubernetes manifests. |
| `DRY_RUN` | `true` | Uses server dry-run only. |
| `VALIDATE_ONLY` | `false` | Stops after validation. |
| `PRUNE` | `false` | Adds `kubectl apply --prune`. Use carefully. |
| `REQUIRE_APPROVAL` | `true` | Requires manual approval before real apply. |

## Flow

```mermaid
flowchart TD
    A[Start build] --> B[Checkout]
    B --> C[Resolve SERVICE_NAME folder]
    C --> D[Configure kubeconfig]
    D --> E[kubectl dry-run client]
    E --> F[kubectl dry-run server]
    F --> G{DRY_RUN or VALIDATE_ONLY?}
    G -->|Yes| H[Finish]
    G -->|No| I[Manual approval]
    I --> J[kubectl apply]
    J --> K[Verify namespace resources and events]
```

## Example: Validate Namespaces

```text
SERVICE_NAME=namespaces
NAMESPACE=
DRY_RUN=true
```

## Example: Apply CoreDNS ConfigMap

```text
SERVICE_NAME=coredns
NAMESPACE=kube-system
DRY_RUN=false
REQUIRE_APPROVAL=true
```

## Notes

- `SERVICE_NAME` accepts only letters, numbers, dot, underscore, and dash.
- `KUBERNETES_ROOT`, `CHART_SUBDIR`, and values paths must be relative paths without `..`.
- Keep `PRUNE=false` unless every manifest has consistent labels and you understand what will be removed.
