# AppCook Wiki

Bienvenue dans le wiki du projet **AppCook**.

Ce wiki sert de point d'entree rapide pour comprendre le projet, le lancer, le deployer et retrouver les documents techniques utiles sans devoir parcourir tout le depot.

## Commencer ici

- [Demarrage rapide](Getting-Started.md)
- [Deploiement](Deployment.md)
- [Architecture](Architecture.md)
- [API backend](API.md)
- [Modele de donnees](Data-Model.md)
- [Admin et exploitation](Admin-and-Security.md)

## A quoi sert ce wiki

- Donner une vue d'ensemble rapide du projet
- Centraliser les liens vers la documentation importante
- Faciliter l'onboarding d'un nouveau contributeur
- Servir de base a une future GitHub Wiki si besoin

Note : l'onglet GitHub Wiki du repository reste une fonctionnalite a activer dans les settings GitHub. Le contenu de ce dossier peut servir de source pour cette publication.

## Sources de reference

Quand un sujet demande plus de detail, ces documents restent la reference principale :

- [README principal](../README.md)
- [Architecture technique detaillee](../ARCHITECTURE.md)
- [Schema DB et migration](../SCHEMA_DB.md)

## Resume du projet

AppCook est le nom du projet technique. L'application servie cote navigateur est une PWA mobile-first affichee sous le titre **Oh non j'ai faim** dans `frontend/index.html` et `frontend/public/manifest.json`.

Elle permet de gerer des recettes et des listes de courses, avec un mode focus pour cuisiner et un espace admin pour maintenir les donnees.

- Frontend : React + Vite
- Backend : FastAPI
- Base de donnees : SQLite
- Infra : Docker Compose + nginx

## Fonctionnalites en place

- Consultation, suggestion, creation, edition, suppression, import et export de recettes
- Focus mode plein ecran avec progression, timer par etape et historique de cuisine
- Liste de courses persistante, cochee article par article, avec report des articles manquants
- Generation de liste depuis plusieurs recettes, portions par recette, bundle optionnel et articles manuels
- Bundles d'articles recurrents pour completer une liste
- Catalogue ingredients avec unite par defaut, affichage des quantites, categorie et fusion
- Stats simples : sessions cuisine, listes terminees, objectif hebdomadaire
- PWA installable, avec cache Workbox des assets et des details recette consultes

## Etat du dossier wiki

Le dossier `appcook.wiki/` est une copie de travail du contenu de wiki. Il contient son propre dossier `.git` et apparait comme non suivi depuis le depot applicatif principal.

## Parcours recommande

Si tu decouvres le projet :

1. Lire [Demarrage rapide](Getting-Started.md)
2. Parcourir [Architecture](Architecture.md)
3. Ouvrir ensuite le [README principal](../README.md) pour les details d'exploitation
