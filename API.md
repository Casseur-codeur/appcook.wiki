# API backend

Le backend expose une API REST FastAPI sous le prefixe `/api`.

## Endpoints principaux

### Recettes

- `GET /api/recipes` : liste filtree par `time_max`, `is_batch`, `category`, `origin`, avec `total_time`
- `GET /api/recipes/suggest` : suggestion aleatoire filtree par temps, en tenant compte de l'historique recent
- `GET /api/recipes/{code}` : detail complet avec ingredients et etapes
- `POST /api/recipes` : creation minimale avec metadonnees et etapes
- `PUT /api/recipes/{code}` : mise a jour des metadonnees
- `DELETE /api/recipes/{code}` : suppression
- `POST /api/recipes/full` : creation complete avec ingredients et etapes
- `PUT /api/recipes/{code}/full` : remplacement complet d'une recette
- `GET /api/recipes/export/all` : export JSON de toutes les recettes
- `GET /api/recipes/{code}/export` : export JSON d'une recette
- `POST /api/recipes/import` : import JSON au format `appcook.recipe.v1`

### Filtres et historique

- `GET /api/categories`
- `GET /api/origins`
- `POST /api/history/{code}` : enregistre une recette cuisinee
- `GET /api/history?limit=20`

### Liste de courses et ingredients

- `POST /api/shopping` : ancien endpoint d'agregation non persistante
- `GET /api/shopping/current` : liste active
- `POST /api/shopping/generate` : genere et persiste une nouvelle liste depuis recettes, portions, bundle et articles manuels
- `PATCH /api/shopping/items/{item_id}` : coche, decoche ou marque un article comme manquant
- `POST /api/shopping/items` : ajoute un article manuel a la liste active
- `DELETE /api/shopping/items/{item_id}` : supprime un article
- `DELETE /api/shopping/current` : archive la liste active
- `GET /api/ingredients/search?q=...`

### Catalogue

- `GET /api/catalog`
- `PUT /api/catalog/{id}`
- `POST /api/catalog/merge`

### Bundles

- `GET /api/bundles`
- `POST /api/bundles`
- `PUT /api/bundles/{bundle_id}`
- `DELETE /api/bundles/{bundle_id}`
- `POST /api/bundles/{bundle_id}/items`
- `PUT /api/bundles/{bundle_id}/items/{item_id}`
- `DELETE /api/bundles/{bundle_id}/items/{item_id}`

### Stats et settings

- `GET /api/stats`
- `GET /api/settings`
- `PUT /api/settings` : met a jour `weekly_goal`

## Payloads importants

### `POST /api/shopping/generate`

```json
{
  "recipe_codes": ["poulet-cajun-riz"],
  "persons": 4,
  "recipe_portions": { "poulet-cajun-riz": 4 },
  "bundle_id": 1,
  "manual_items": [
    { "name": "Liquide vaisselle", "qty": 1, "unit": "piece", "category": "Hygiene" }
  ],
  "include_optional": false
}
```

`recipe_portions` est prioritaire sur `persons` quand il est fourni. La reponse contient `list`, `issues` et `missing_from_previous`.

### `PATCH /api/shopping/items/{item_id}`

```json
{
  "checked": true,
  "missing": false
}
```

Si `missing` vaut `true`, l'article compte comme traite dans la progression et peut etre repropose a la prochaine generation de liste.

### `POST /api/recipes/full` et `PUT /api/recipes/{code}/full`

Ces endpoints sont ceux utilises par l'editeur admin. Ils remplacent la recette complete : metadonnees, ingredients, etapes et liens entre etapes et ingredients.

## Comportement attendu

- Les recettes sont identifiees cote URL par leur `code`
- Les quantites sont basees sur `base_servings`
- La liste de courses agrege les ingredients compatibles par unite canonique
- La liste de courses persistante remplace l'ancienne generation simple dans l'interface
- Un article marque `missing` compte comme traite et peut etre propose a la liste suivante
- Le Focus Mode appelle `/api/history/{code}` a la fin d'une recette
- Les endpoints ne sont pas authentifies dans le code actuel

## Ou regarder dans le code

- [`backend/main.py`](../backend/main.py)
- [`backend/db.py`](../backend/db.py)

## Reference fonctionnelle

Pour la vue d'ensemble de l'API et des flux :

- [Architecture technique detaillee](../ARCHITECTURE.md)
