# Demarrage rapide

Cette page permet de lancer AppCook rapidement en local ou via Docker.

## Prerequis

- Docker Desktop pour un lancement conteneurise
- Python 3.11+ pour le backend en local
- Node.js 20+ pour le frontend en local

## Option 1 - Docker

Depuis la racine du projet :

```bash
docker compose up --build
```

Par defaut :

- `http://localhost:8082`

Pour peupler la base avec des donnees d'exemple :

```bash
docker exec appcook_api python seed.py
```

## Option 2 - Developpement local

### Backend

```bash
cd backend
pip install -r requirements.txt
mkdir -p data
python seed.py
python -m uvicorn main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Application disponible sur `http://localhost:5173`.

En mode dev local, Vite proxyfie les appels `/api` vers le backend sur `localhost:8000`.

## Base de donnees

Par defaut le backend utilise `backend/data/recettes.db`.

En Docker, `docker-compose.yml` definit :

```text
APPCOOK_DB_FILE=/data/recettes.db
```

et monte le volume `/volume1/docker/appcook/data:/data`.

## Pages et docs utiles ensuite

- [Deploiement](Deployment.md)
- [Architecture](Architecture.md)
- [Admin et exploitation](Admin-and-Security.md)
- [README principal](../README.md)
