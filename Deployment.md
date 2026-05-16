# Deploiement

Cette page resume le mode de deploiement prevu pour AppCook.

## Mode cible

Le projet est concu pour tourner via Docker Compose avec :

- un conteneur frontend nginx
- un conteneur backend FastAPI
- une base SQLite stockee sur volume

## Compose actuel

Le fichier [`docker-compose.yml`](../docker-compose.yml) construit les images localement :

- `api` construit depuis `./backend`
- `frontend` construit depuis `./frontend`
- le frontend expose `8082:80`
- l'API utilise `APPCOOK_DB_FILE=/data/recettes.db`
- la base est montee depuis `/volume1/docker/appcook/data:/data`

Commande de deploiement :

```bash
docker compose up --build -d
```

## Reseau

Le conteneur frontend nginx :

- sert le build React depuis `/usr/share/nginx/html`
- applique le fallback SPA vers `index.html`
- proxyfie `/api/` vers `http://api:8000/api/`

Il n'y a pas de configuration HTTPS dans le code actuel. Si HTTPS est necessaire en production, il doit etre gere par un reverse proxy externe ou par une future evolution de la configuration nginx/compose.

## Publication d'images

Le depot actuel ne contient pas de workflow GitHub Actions pour publier des images sur GHCR. Les scripts `.bat` a la racine servent de raccourcis locaux pour lancer, relancer, pousser ou seeder selon l'environnement de travail.

## Reference

- [README principal](../README.md)
- [docker-compose.yml](../docker-compose.yml)
- [frontend/nginx.conf](../frontend/nginx.conf)
