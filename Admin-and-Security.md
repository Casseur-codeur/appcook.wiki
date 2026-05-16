# Admin et exploitation

## Espace admin

L'interface admin est disponible sous `/admin`.

Fonctions presentes :

- gestion des recettes
- creation et edition complete d'une recette
- catalogue ingredients
- fusion d'ingredients
- bundles de courses
- import/export JSON

## Securite actuelle

Le code actuel ne met pas de protection par token sur les routes admin ou API. Le backend autorise les origines CORS avec `allow_origins=["*"]`.

En pratique, l'application doit donc etre consideree comme une application de reseau prive tant qu'une couche d'authentification ou un reverse proxy protege n'a pas ete ajoute.

## Recommandations

- Ne pas exposer directement AppCook sur Internet sans protection externe
- Utiliser Tailscale, VPN, reverse proxy authentifie ou filtrage reseau si acces distant
- Restreindre CORS dans `backend/main.py` avant une exposition publique
- Ajouter une authentification applicative si l'admin doit etre accessible hors reseau prive

## Donnees

La base SQLite est le point critique a sauvegarder :

- local : `backend/data/recettes.db`
- Docker : chemin cible de `APPCOOK_DB_FILE`, actuellement `/data/recettes.db`

Le volume Docker configure dans `docker-compose.yml` pointe vers `/volume1/docker/appcook/data`.

## Reference

- [backend/main.py](../backend/main.py)
- [backend/db.py](../backend/db.py)
- [docker-compose.yml](../docker-compose.yml)
