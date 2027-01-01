
Argo CD App of Apps (GitOps Practice)

One root-app manages three applications (Nginx, Apache and Online Shop) on a local Kubernetes cluster. Git is the single source of truth.

Architecture
flowchart TD
    A[kubectl apply root-app.yml] --> R[root-app]
    R --> P[AppProject: app-project]
    R --> N[nginx-child]
    R --> H[apache-child]
    R --> O[online-shop-child]
    N --> NS[(namespace: app-projects)]
    H --> NS
    O --> NS
