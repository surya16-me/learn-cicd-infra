# learn-cicd-infra

Repository khusus infrastruktur CI/CD & GitOps (terpisah dari sample app `learn-ci-cd`).

## Struktur
- `ci/` — Docker Compose stack untuk Jenkins (`http://localhost:8081`) & SonarQube (`http://localhost:9000`).

## Menjalankan CI Stack Lokal
```bash
cd ci
docker compose up -d --build
```
