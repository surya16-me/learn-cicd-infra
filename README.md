# learn-cicd-infra

Repository khusus infrastruktur CI/CD & GitOps (terpisah dari sample app `learn-ci-cd`).

## Struktur
- `ci/` — Docker Compose stack untuk Jenkins (`http://localhost:8081`) & SonarQube (`http://localhost:9000`).
- `k8s/` — Konfigurasi cluster Kubernetes lokal (`kind`).
- `apps/learn-ci-cd/` — Kubernetes manifests (`Deployment`, `Service`) yang dipantau ArgoCD.
- `argocd/` — Manifest `Application` ArgoCD (`https://localhost:8443`).

## Menjalankan CI Stack Lokal
```bash
cd ci
docker compose up -d --build
```

## Menjalankan Kubernetes Lokal (`kind`) & ArgoCD
```bash
kind create cluster --config k8s/kind-config.yaml
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```
