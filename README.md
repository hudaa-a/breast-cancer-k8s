# Breast Cancer sur Kubernetes

Stack d’inférence pour le jeu Breast Cancer, déployée sur Minikube.

Un Job entraîne deux modèles et les dépose dans MinIO. Une API FastAPI les charge et répond aux prédictions. Redis compte les appels et met en cache les résultats. Streamlit affiche la page. L’Ingress publie le tout sur `http://bc.local`.

Travail réalisé par **Erimi Houda**, module Cloud Computing, Université Mundiapolis, encadré par **M. Mohamed Ameksa**.

Le compte rendu à rendre est [`rapport/RAPPORT.pdf`](rapport/RAPPORT.pdf).

## Ce qui tourne

```text
navigateur ── bc.local ── Ingress nginx
                              ├─ /api*  → Service bc-api:8000   → 3 Pods FastAPI
                              └─ /*     → Service bc-front:80  → Streamlit :8501

API ── minio:9000 ── bucket models/v1
API ── base:6379  ── Redis
```

| Pièce | Image | Rôle |
|---|---|---|
| Job `bc-train-v1` | `bc-trainer:1.0` | entraîne la v1, algorithme linear |
| Job `bc-train-v2` | `bc-trainer:1.0` | entraîne la v2, algorithme forest |
| Deployment `minio` | `cgr.dev/chainguard/minio` | stocke les modèles |
| Deployment `redis` | `redis:7-alpine` | compteur et cache, Service nommé `base` |
| Deployment `bc-api` | `bc-api:1.0` | trois répliques, port 8000 |
| Deployment `bc-front` | `bc-front:1.0` | page Streamlit |
| Ingress `bc-ingress` | nginx | hôte `bc.local` |

Les modèles v1, ceux qui sont servis après le retour arrière :

| | accuracy | F1 | R² | MAE |
|---|---|---|---|---|
| linear | 0,9825 | 0,9861 | 0,9952 | 15,37 |

La v2 (forêt) classe moins bien (accuracy 0,9561, F1 0,9655) et régresse mieux (R² 0,9981, MAE 7,69). Le Deployment est revenu sur la v1.

## Dépôt

```text
.github/workflows/
  ci.yml          teste la stack sur un Minikube jetable
  cd.yml          met à jour l'API sur le PC du TP
tp ml-k8s/
  app/            trainer, API, front
  k8s/            manifestes, de 00 à 12
  scripts/        construction des images et test de l’API
rapport/
  RAPPORT.pdf     compte rendu
  figures/        captures gardées pour le rapport
```

## CI et CD

À chaque push, `ci.yml` construit les images dans un Minikube éphémère, crée les Secrets à partir des secrets GitHub, applique les manifestes dans l'ordre du TP et appelle `/api/info`. Si cette CI est verte sur `main`, `cd.yml` tourne sur un runner auto-hébergé, le PC où Minikube est déjà installé. Il charge `bc-api:<commit>` et fait un rolling update du conteneur `api`. Si le test `http://bc.local/api/info` échoue, il annule le déploiement.

Les trois secrets à créer dans Settings, Secrets and variables, Actions : `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`, `API_KEY`. Les valeurs sont celles de l'énoncé. Le runner auto-hébergé doit voir `docker`, `minikube`, `kubectl`, et `bc.local` (tunnel déjà ouvert).

L’ordre d’application des manifestes est celui des numéros de fichiers. `12-api-v2.yaml` est la mise à jour vers `bc-api:2.0` et les modèles `v2`. `kubectl rollout undo deployment/bc-api` revient à la révision v1.

## Lancer le cluster

Prérequis : Docker Desktop, Minikube, kubectl. Le driver utilisé ici est docker, sous Windows.

```powershell
minikube start
minikube addons enable ingress
minikube addons enable metrics-server

docker build -t bc-trainer:1.0 ".\tp ml-k8s\app\trainer"
docker build -t bc-api:1.0 --build-arg APP_VERSION=1.0 ".\tp ml-k8s\app\api"
docker build -t bc-api:2.0 --build-arg APP_VERSION=2.0 ".\tp ml-k8s\app\api"
docker build -t bc-front:1.0 ".\tp ml-k8s\app\front"

minikube image load bc-trainer:1.0
minikube image load bc-api:1.0
minikube image load bc-api:2.0
minikube image load bc-front:1.0
```

Puis, depuis la racine du dépôt, dans l’ordre : Secrets, ConfigMaps, MinIO, Job v1, Redis, API, front, Ingress. Le Job v2 et le manifeste `12-api-v2.yaml` ne servent que pour la deuxième partie du TP.

Les images `bc-*` sont locales. Les manifestes les tirent avec `imagePullPolicy: IfNotPresent`.

Sous Windows, l’accès au nom `bc.local` demande deux choses : la ligne `127.0.0.1 bc.local` dans le fichier hosts, et `minikube tunnel` dans un terminal administrateur. Le tunnel reste ouvert tant qu’on utilise la page.

Les identifiants MinIO et la clé d’API sont ceux de l’énoncé. Le fichier local s’appelle `tp ml-k8s/k8s/01-secrets.yaml`. Il n’est pas dans le dépôt : un Secret n’est que du Base64, et l’énoncé demande de ne pas le publier. La structure des deux Secrets est dans `01-secrets.example.yaml`.
