# Architecture

## Stack

- Frontend : React + Vite
- Backend : FastAPI
- Base de donnees : SQLite
- Reverse proxy : nginx
- Orchestration : Docker Compose

## Flux principal

```text
Client mobile / navigateur
  -> nginx frontend
  -> proxy /api/*
  -> FastAPI
  -> SQLite
```

## Organisation du depot

- `frontend/` : SPA React, pages, composants, styles
- `backend/` : API FastAPI, acces base de donnees, seed
- `frontend/public/` : manifest, service worker public et assets statiques servis par Vite/nginx
- `recettes_exemple/` : recettes JSON d'exemple
- `db_reference/` : reference historique de la couche SQLite
- `appcook.wiki/` : contenu du wiki, stocke comme depot wiki separe
- `docker-compose.yml` : orchestration locale/NAS

## Points fonctionnels notables

- Interface mobile-first
- Bottom navigation : courses, recettes, admin
- Focus mode pour suivre les etapes d'une recette et enregistrer l'historique
- Liste de courses persistante generee a partir des recettes, bundles et articles manuels
- Report possible des articles manquants sur la liste suivante
- Espace admin pour gerer recettes, bundles, catalogue et import/export JSON
- Stats simples avec objectif hebdomadaire configurable
- PWA via `vite-plugin-pwa`; le build genere `manifest.webmanifest` et un service worker Workbox

## PWA et cache

Deux elements coexistent dans le frontend :

- `frontend/public/manifest.json`, reference par `frontend/index.html`, avec le nom affiche **Oh non j'ai faim**
- la configuration `VitePWA` dans `frontend/vite.config.js`, qui genere aussi un `manifest.webmanifest` au build

Le service worker minimal dans `frontend/public/sw.js` existe dans les sources, mais le build VitePWA genere le service worker de production. La configuration Workbox met en cache les assets statiques et les appels `GET /api/recipes/...` pour permettre de rouvrir des details recette deja consultes.

## Routage frontend

Les routes principales sont definies dans `frontend/src/App.jsx` :

- `/` : accueil
- `/recipes` et `/recipes/:code` : grille et detail recette
- `/recipes/:code/focus` : mode focus plein ecran
- `/shopping`, `/shopping/new`, `/shopping/list` : selection, generation et liste active
- `/stats` : statistiques
- `/admin/*` : recettes, catalogue, bundles, import/export

## Deploiement actuel

Le compose local construit les images depuis `backend/` et `frontend/`.

- API FastAPI : service `api`, port interne `8000`, base dans `/data/recettes.db`
- Frontend nginx : service `frontend`, port host `8082` vers port conteneur `80`
- nginx sert la SPA et proxyfie `/api/` vers `http://api:8000/api/`

En developpement local, `frontend/vite.config.js` proxyfie `/api` vers `http://localhost:8000`.

## Lecture recommandee

Cette page est un resume. Pour le schema complet et les choix techniques :

- [Architecture technique detaillee](../ARCHITECTURE.md)
