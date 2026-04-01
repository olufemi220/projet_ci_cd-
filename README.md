# VitalSync - Chaine CI/CD conteneurisee

Projet DevOps complet pour l'epreuve E6: API Node.js/Express, frontend statique via Nginx, PostgreSQL, Docker Compose, pipeline GitHub Actions et manifestes Kubernetes.

## Architecture

- `backend/` : API REST Express exposee sur le port `3000`
- `frontend/` : page statique servie par Nginx sur le port `80`, avec proxy `/api/*` vers le backend
- `database/` : PostgreSQL (image officielle)
- `docker-compose.yml` : orchestration locale des 3 services
- `.github/workflows/ci-cd.yml` : pipeline CI/CD
- `kubernetes/` : ressources Deployment/Service/Ingress/Secret

## Prerequis

- Docker >= 24
- Docker Compose v2
- Node.js >= 20 (pour execution locale backend hors Docker)
- Git >= 2.40

## Lancement en local

1. Creer un fichier `.env` a partir de l'exemple :

```bash
cp .env.example .env
```

2. Lancer la stack :

```bash
docker compose up -d --build
```

3. Verifier :

- Frontend: [http://localhost:8080](http://localhost:8080)
- Backend health: [http://localhost:3000/health](http://localhost:3000/health)

4. Arreter :

```bash
docker compose down
```

## Pipeline CI/CD (GitHub Actions)

Le workflow est dans `.github/workflows/ci-cd.yml` avec 3 jobs:

1. **Lint and tests**  
   Installe les dependances backend, execute ESLint puis Jest.
2. **Build and push Docker images**  
   Build les images `backend` et `frontend`, tague avec `${{ github.sha }}` puis push sur GHCR.
3. **Deploy staging and health check**  
   Demarre la stack via `docker compose`, teste `http://localhost:3000/health`, echoue si indisponible.

Declencheurs:

- `push` sur `develop`
- `pull_request` vers `main`

## Choix techniques et justifications

- **Node 20 Alpine**: image legere et LTS, reduit temps de transfert.
- **Multi-stage backend Dockerfile**: isolation phase tests/build vs runtime, image finale plus petite.
- **Nginx frontend**: serveur HTTP stable pour contenu statique + reverse proxy simple.
- **Tag d'image par SHA**: tracabilite parfaite d'une image vers un commit, evite les ambiguities de `latest`.
- **Reseau bridge dedie compose**: isolation du projet et resolution DNS interne via noms de services.
- **Volume PostgreSQL**: persistance des donnees entre redemarrages.

## Schema d'architecture (Mermaid)

```mermaid
flowchart LR
    U[Utilisateur navigateur] -->|HTTP 8080| F[Frontend Nginx]
    F -->|/api/* proxy| B[Backend Express 3000]
    B -->|SQL| D[(PostgreSQL)]
    CI[GitHub Actions] -->|build + push| R[GHCR Registry]
    R --> K8S[Kubernetes Deployments]
```

## Kubernetes

Dossier `kubernetes/`:

- `backend-deployment.yaml` (inclut Secret DB + livenessProbe)
- `backend-service.yaml` (ClusterIP)
- `frontend-deployment.yaml`
- `frontend-service.yaml`
- `frontend-ingress.yaml`
