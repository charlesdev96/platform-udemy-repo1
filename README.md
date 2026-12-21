# platform-udemy-repo1

Platform engineering setup: Helm, Argo CD and Crossplane on a Kubernetes cluster.

## Prerequisites

- A running Kubernetes cluster (for example kind, minikube or Docker Desktop)
- `kubectl` installed and pointing at that cluster:

```bash
kubectl config current-context
kubectl get nodes
```

## Repository layout

```
infrastructure/
├── argocd/
│   └── namespace/
│       └── argocd-space.yaml           # Namespace: argocd
└── crossplane/
    └── namespace/
        └── crossplane-namespace.yaml   # Namespace: crossplane-system
```

## 1. Install Helm

Pick the command for your operating system.

**Windows (PowerShell)**

```powershell
winget install Helm.Helm
# or, with Chocolatey:
choco install kubernetes-helm
```

**macOS**

```bash
brew install helm
```

**Linux**

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Check that it works:

```bash
helm version
```

## 2. Create the namespaces

```bash
kubectl apply -f infrastructure/argocd/namespace/argocd-space.yaml
kubectl apply -f infrastructure/crossplane/namespace/crossplane-namespace.yaml

kubectl get namespaces argocd crossplane-system
```

## 3. Install Argo CD

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

helm install argocd argo/argo-cd \
  --namespace argocd \
  --wait
```

Check the pods:

```bash
kubectl get pods -n argocd
```

### Log in to the Argo CD UI

Forward the server port:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Then open https://localhost:8080. The username is `admin`. To get the initial password:

**Linux / macOS / Git Bash**

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

**Windows (PowerShell)**

```powershell
$pw = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($pw))
```

## 4. Install Crossplane

```bash
helm repo add crossplane-stable https://charts.crossplane.io/stable
helm repo update

helm install crossplane crossplane-stable/crossplane \
  --namespace crossplane-system \
  --wait
```

Check the install:

```bash
kubectl get pods -n crossplane-system
kubectl api-resources | grep crossplane
```

## You apply the argocd
kubectl apply -f infrastructure/argocd/applications/application.yaml


## Uninstall

```bash
helm uninstall crossplane -n crossplane-system
helm uninstall argocd -n argocd

kubectl delete -f infrastructure/crossplane/namespace/crossplane-namespace.yaml
kubectl delete -f infrastructure/argocd/namespace/argocd-space.yaml
```

> **Note:** the multi-line commands use `\` for line continuation (Bash / Git Bash).
> In PowerShell, put the command on one line or use a backtick (`` ` ``) instead.
