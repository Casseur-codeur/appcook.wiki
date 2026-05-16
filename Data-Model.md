# Modele de donnees

Le modele AppCook repose sur une base SQLite centree sur les recettes, leurs ingredients, leurs etapes et les alias de normalisation.

## Tables principales

- `recipes`
- `ingredient_catalog`
- `recipe_ingredients`
- `steps`
- `step_ingredients`
- `ingredient_alias`
- `unit_alias`
- `cooking_history`
- `shopping_bundles`
- `shopping_bundle_items`
- `shopping_list`
- `shopping_list_items`
- `user_settings`

## Champs principaux

### `recipes`

- `code` : slug unique utilise dans les URLs et l'API
- `name`, `category`, `origin`, `base_servings`, `is_batch`, `notes`
- les anciennes colonnes Cookeo ne sont pas creees par le schema v2

### `ingredient_catalog`

- `name` : nom canonique affiche
- `norm_name` : nom normalise pour eviter les doublons
- `default_unit` : unite canonique pour l'agregation des courses
- `show_qty_in_list` : indique si la quantite doit apparaitre dans la liste
- `category` : categorie de rayon pour la liste de courses

### `shopping_list_items`

- `checked` : article coche comme trouve
- `missing` : article marque comme introuvable
- `source` : origine de l'article (`recipe`, `bundle`, `manual`, ou valeur future)
- `position` : ordre d'affichage dans la categorie

## Idees clefs

- `recipes.code` sert d'identifiant stable dans l'API
- `base_servings` definit l'echelle de reference pour les quantites
- `recipes.category`, `recipes.origin` et `recipes.is_batch` alimentent les filtres
- `ingredient_catalog` contient les ingredients canoniques
- `ingredient_catalog.default_unit`, `show_qty_in_list` et `category` pilotent la liste de courses
- `ingredient_alias` et `unit_alias` servent a la normalisation
- `step_ingredients` relie une etape aux ingredients utilises dans cette etape
- `cooking_history` est alimente par le Focus Mode a la fin d'une recette
- `shopping_list` garde la liste active ou archivee, `shopping_list_items` garde les articles
- `shopping_list_items.missing` marque un article introuvable a reproposer ensuite
- `user_settings` stocke notamment `weekly_goal`
- `db.ensure_schema` active `PRAGMA foreign_keys = ON` et `PRAGMA journal_mode=WAL`

## Points d'attention

- Eviter les doublons en s'appuyant sur `norm_name`
- Verifier la compatibilite des unites pour l'agregation des courses
- Respecter `show_qty_in_list` pour les ingredients dont la quantite ne doit pas apparaitre
- Les migrations sont idempotentes dans `db.ensure_schema`
- Les anciennes colonnes Cookeo ne sont pas creees par le schema v2
- Le code cree progressivement les colonnes manquantes (`origin`, `is_batch`, `category`, `missing`, etc.) mais ne supprime pas automatiquement les anciennes colonnes d'une base existante

## Migration et detail complet

Le document de reference pour les tables conservees, les champs supprimes et le script de migration est :

- [Schema DB et migration](../SCHEMA_DB.md)
