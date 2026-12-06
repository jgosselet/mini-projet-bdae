# API d'analyse de sentiment — Mise en production Cloud & MLOps

Ce dépôt contient l'industrialisation complète d'une API de classification de sentiment (FastAPI, `scikit-learn`, PostgreSQL) réalisée dans le cadre du module **Big Data et architecture d'externalisation** (Master 1 IA & Data Computing — INSA Hauts-de-France / UPHF).

## Architecture du projet

```text
├── app/                         # Code source de l'API FastAPI (routes, modèle, métriques, BDD)
├── models/                      # Modèles pré-entraînés scikit-learn (v1 et v2)
├── tests/                       # Tests unitaires et d'intégration (pytest)
├── k8s/                         # Manifests Kubernetes (ConfigMap, Secret, PVC, Postgres, API, Service)
├── observability/               # Configuration Helm de l'agent Grafana Alloy
│   └── alloy-values.yaml
├── .github/workflows/           # Pipeline CI/CD GitHub Actions (Lint, Tests, Build & Push GHCR)
│   └── ci-cd.yml
├── Dockerfile                   # Build multi-stage Python 3.12 non-root (< 800 Mo)
├── docker-compose.yml           # Orchestration locale API + PostgreSQL
└── README.md
```

---

## Prérequis

* **Git**
* **Docker Desktop** avec **Kubernetes activé** (*Settings > Kubernetes > Enable Kubernetes*)
* **kubectl** et **Helm** (v3+)
* Un compte **Grafana Cloud** (région Europe) pour la supervision

---

## 1. Cloner le dépôt

```bash
git clone https://github.com/jgosselet/mini-projet-bdae.git
cd mini-projet-bdae
```

---

## 2. Lancer la stack en local avec Docker Compose (Étape 1)

Cette commande construit l'image multi-stage de l'API (utilisateur non-root, < 800 Mo) et démarre PostgreSQL avec un volume persistant et des vérifications de santé (*healthchecks*) :

```bash
docker compose up --build -d
```

### Tester l'API

* **Page web interactive :** http://localhost:8000
* **Documentation Swagger :** http://localhost:8000/docs
* **Requête de prédiction (PowerShell) :**
  ```powershell
  curl.exe -X POST http://localhost:8000/predict -H "Content-Type: application/json" -d '{\"text\": \"Un film magnifique, je le recommande !\"}'
  ```
* **Requête de prédiction (Linux / macOS) :**
  ```bash
  curl -X POST http://localhost:8000/predict \
    -H "Content-Type: application/json" \
    -d '{"text": "Un film magnifique, je le recommande !"}'
  ```

Pour arrêter et nettoyer les conteneurs locaux avant de passer sur Kubernetes :

```bash
docker compose down
```

---

## 3. Intégration et Livraison Continues — CI/CD (Étape 2)

Le pipeline `.github/workflows/ci-cd.yml` est déclenché automatiquement sur chaque `push` et `pull_request` :
1. **Qualité & Tests :** vérification du style avec `ruff` et exécution des tests automatisés avec `pytest`.
2. **Build & Publication :** construction de l'image Docker et publication sur **GitHub Container Registry (GHCR)** lors d'une fusion sur la branche `main` protégée.

---

## 4. Déployer sur Kubernetes (Étape 3)

Sélectionnez le contexte Kubernetes local de Docker Desktop, puis appliquez les manifests :

```bash
kubectl config use-context docker-desktop
kubectl apply -f k8s/
```

Vérifiez que PostgreSQL (`PVC`), les 2 réplicas de `sentiment-api` (sondes `/health` et `/health/live`) et le Service sont actifs :

```bash
kubectl get pods,svc,pvc
```

### Tester l'API et la haute disponibilité

```powershell
# Vérifier l'état de santé de l'API et de la base PostgreSQL
curl.exe http://localhost:8000/health

# Tester la résilience en supprimant un pod pendant le trafic
kubectl delete pod -l app=sentiment-api --field-selector=status.phase=Running --wait=false
```

---

## 5. Observabilité et Alerting avec Grafana Cloud (Étape 4)

La collecte des métriques `/metrics` de l'API et des métriques du cluster (cAdvisor) est assurée par **Grafana Alloy**, déployé via Helm.

### 1. Créer le Secret Kubernetes pour Grafana Cloud

Remplacez `<PROMETHEUS_ID>` et `<GRAFANA_CLOUD_TOKEN>` par vos identifiants Grafana Cloud (*Metrics > Details*) :

```bash
kubectl create secret generic grafana-cloud-secret \
  --from-literal=PROMETHEUS_USERNAME="<PROMETHEUS_ID>" \
  --from-literal=PROMETHEUS_PASSWORD="<GRAFANA_CLOUD_TOKEN>"
```

### 2. Déployer l'agent Grafana Alloy via Helm

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm install alloy grafana/alloy -f observability/alloy-values.yaml
```

### 3. Simuler une panne pour valider l'alerting

Injectez temporairement un taux d'erreur de 50 % sur l'API pour déclencher l'alerte configurée (`Taux erreurs API eleve` > 5 %) :

```bash
kubectl set env deployment/sentiment-api FAULT_ERROR_RATE=0.5
```

Rétablissez ensuite le fonctionnement normal de l'API :

```bash
kubectl set env deployment/sentiment-api FAULT_ERROR_RATE-
```

---

## Référence des endpoints et variables d'environnement

| Route | Méthode | Description |
| :--- | :--- | :--- |
| `/` | `GET` | Interface web de test de l'API |
| `/predict` | `POST` | Analyse le sentiment d'un texte JSON `{"text": "..."}` |
| `/history` | `GET` | Retourne l'historique des dernières prédictions enregistrées en base |
| `/health` | `GET` | *Readiness probe* : vérifie l'API et la connexion PostgreSQL |
| `/health/live` | `GET` | *Liveness probe* : vérifie uniquement que le processus API répond |
| `/metrics` | `GET` | Expose les métriques techniques, ML et métier au format Prometheus |

| Variable | Défaut | Rôle |
| :--- | :--- | :--- |
| `MODEL_VERSION` | `v1` | Version du modèle actif (`v1` ou `v2`) |
| `DATABASE_URL` | `sqlite:///./predictions.db` | URL de connexion PostgreSQL en production |
| `FAULT_ERROR_RATE` | `0` | Taux d'erreurs HTTP 500 simulées (ex: `0.5` = 50 %) |
| `FAULT_LATENCY_MS` | `0` | Latence artificielle ajoutée en millisecondes |
