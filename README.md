# CI/CD Pipeline

This folder contains Jenkins pipelines for deploying Kubernetes resources from the `kubernetes` folder.

- `kube-yaml-deploy/Jenkinsfile` applies plain Kubernetes YAML files with `kubectl apply`.
- `helm-deploy/Jenkinsfile` deploys wrapper charts with `helm upgrade --install`.

Both pipelines are designed to deploy one service folder at a time by using `SERVICE_NAME`, for example:

- `namespaces`
- `coredns`
- `ip-masq`
- `storage-class`
- `argocd`
- `nginx-ingress`
- `agic`

## Repository Layout

```text
self-learning/
  cicd-pipeline/
    kube-yaml-deploy/
      Jenkinsfile
      README.md
    helm-deploy/
      Jenkinsfile
      README.md
  kubernetes/
    namespaces/
      namespaces.yaml
    coredns/
      coredns-configmap.yaml
    argocd/
      Chart.yaml
      values.yaml
    agic/
      helmchart/
        Chart.yaml
        values.yaml
```

## Authentication Modes

The pipelines support these cluster authentication modes:

| `AUTH_METHOD` | Use case | Required parameters |
| --- | --- | --- |
| `kubeconfig` | Jenkins has a Secret file credential containing kubeconfig | `KUBECONFIG_CREDENTIAL_ID` |
| `aws-eks` | Jenkins agent uses AWS CLI to reach EKS | `CLUSTER_NAME`, `AWS_REGION` |
| `azure-aks` | Jenkins agent uses Azure CLI to reach AKS | `CLUSTER_NAME`, `AZURE_RESOURCE_GROUP` |
| `current-context` | Jenkins agent already has a valid kube context | optional `KUBE_CONTEXT` |

## Manifest Source Options

If the Jenkins job checks out a repo that already contains the `kubernetes` folder, keep:

```text
MANIFEST_REPO_URL = empty
KUBERNETES_ROOT   = kubernetes
```

If the pipeline repo and Kubernetes repo are separate, set:

```text
MANIFEST_REPO_URL    = https://github.com/<org>/<kubernetes-repo>.git
MANIFEST_REPO_BRANCH = main
KUBERNETES_ROOT      = kubernetes
```

## Safety Features

- Defaults to `DRY_RUN=true`.
- Validates service names and relative paths before running shell commands.
- Runs client-side and server-side validation before applying.
- Supports manual approval before real deploys.
- Uses isolated kubeconfig and Helm cache inside the Jenkins workspace.
- Cleans workspace secrets after each run.
- Helm deploy uses `--atomic`, `--wait`, and `--timeout 10m`.

## High-Level Flow

```mermaid
flowchart TD
    A[Jenkins build with parameters] --> B[Checkout pipeline repo]
    B --> C{MANIFEST_REPO_URL set?}
    C -->|Yes| D[Checkout Kubernetes repo]
    C -->|No| E[Use Kubernetes folder from current checkout]
    D --> F[Resolve service path]
    E --> F
    F --> G[Configure kubeconfig]
    G --> H[Validate]
    H --> I{Dry run only?}
    I -->|Yes| J[Finish without cluster change]
    I -->|No| K[Manual approval]
    K --> L[Apply or Helm upgrade]
    L --> M[Verify release/resources]
```

## Jenkins Agent Requirements

Install these tools on the Jenkins agent:

- `git`
- `kubectl`
- `helm`
- `aws` CLI when using `AUTH_METHOD=aws-eks`
- `az` CLI when using `AUTH_METHOD=azure-aks`

Recommended Jenkins plugins:

- Pipeline
- Credentials Binding
- Git
- Workspace Cleanup
- AnsiColor

## First Run Recommendation

Start with dry-run builds:

```text
DRY_RUN=true
VALIDATE_ONLY=false
REQUIRE_APPROVAL=true
```

After validation passes, run a real deploy:

```text
DRY_RUN=false
VALIDATE_ONLY=false
REQUIRE_APPROVAL=true
```
