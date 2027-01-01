# Argo CD App of Apps (GitOps Practice)

One `root-app` manages three applications (Nginx, Apache and Online Shop) on a local Kubernetes cluster. Git is the single source of truth.

## Architecture

```mermaid
flowchart TD
    A[kubectl apply root-app.yml] --> R[root-app]
    R --> P[AppProject: app-project]
    R --> N[nginx-child]
    R --> H[apache-child]
    R --> O[online-shop-child]
    N --> NS[(namespace: app-projects)]
    H --> NS
    O --> NS
```

## Folder structure

```
app_of_apps/
├── root-app.yml                 # applied manually, once
├── apps/
│   ├── argocd/                  # read by root-app (recursive)
│   │   ├── project.yaml
│   │   ├── apache/application.yml
│   │   ├── nginx/application.yml
│   │   └── online_shop_app/application.yml
│   └── manifests/               # read by the child apps
│       ├── apache_manifests/
│       ├── nginx_manifests/
│       └── online_shop_manifests/
└── screenshots/
```

| Application | Replicas | NodePort |
|---|---|---|
| nginx-child | 6 | 30080 |
| apache-child | 3 | 30081 |
| online-shop-child | 5 | 30082 |

## Prerequisites

- macOS with [Docker Desktop](https://www.docker.com/products/docker-desktop/) and Kubernetes enabled
- `kubectl` and `git`
- Argo CD CLI: `brew install argocd`

## 1. Start the cluster

```bash
open -a Docker
kubectl config use-context docker-desktop
kubectl get nodes
```

## 2. Install Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=300s
```

## 3. Open the Argo CD UI

Keep this terminal open:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

In a new tab, get the initial password (username: `admin`):

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

Open https://localhost:8080, then log in with the CLI as well:

```bash
argocd login localhost:8080 --username admin --insecure
```

## 4. Deploy the project

```bash
git clone https://github.com/Raa9/argocd-gitops.git
cd argocd-gitops
kubectl apply -f app_of_apps/root-app.yml
```

## 5. Verify

```bash
argocd app list
kubectl get pods,svc -n app-projects
```

`root-app` and its three child apps should be `Synced` and `Healthy`.

![All applications](screenshots/02-applications.png)
![root-app tree](screenshots/03-root-app-tree.png)
![Terminal output](screenshots/04-terminal.png)

> `nginx-gitops` in the terminal output is a separate app, not part of this App of Apps.

## 6. Open the applications

Run each command in its own terminal tab:

```bash
kubectl port-forward svc/nginx-service -n app-projects 8081:80
kubectl port-forward svc/apache-service -n app-projects 8082:80
kubectl port-forward svc/online-shop-service -n app-projects 8083:80
```

### Nginx: http://localhost:8081
![Nginx](screenshots/05-nginx.png)

### Apache: http://localhost:8082
![Apache](screenshots/06-apache.png)

### Online Shop: http://localhost:8083
![Online Shop](screenshots/07-online-shop.png)

## Troubleshooting

| Error | Fix |
|---|---|
| `namespace ... is not permitted in project` | Use a namespace listed in `project.yaml` destinations |
| `cluster "https://kubernetes.default.svc." not found` | Remove the trailing dot from the server URL |
| `yaml: did not find expected key` | Fix indentation in the named file |
| `provided port is already allocated` | Use a different `nodePort` |

## Cleanup

```bash
argocd app delete argocd/root-app --cascade=false -y
argocd app delete argocd/apache-child argocd/nginx-child argocd/online-shop-child --cascade -y
kubectl delete appproject app-project -n argocd
kubectl delete namespace app-projects
```
