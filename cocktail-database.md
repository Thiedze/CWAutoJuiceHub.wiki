```mermaid
---
title: Cocktails
---
erDiagram
    RECIPE {
        int id
        string name
        string base64Image
    }
   RECIPE ||--|{ RECIPE_INGREDIENT : has
   RECIPE_INGREDIENT {
        int recipe_id
        int ingredient_id
        float quantity
        int position
    }
    INGREDIENT ||--o{ RECIPE_INGREDIENT : "used in"
    INGREDIENT {
        int id
        string name
        string base64Image
        enum type
        float g_per_ml
    }
    BAY |o--o| INGREDIENT : holds
    BAY {
        int id
        int ingredient_id
        float volume_ml
    }
```

* `INGREDIENT.type` is `ALCOHOLIC`, `NON_ALCOHOLIC` or `SOLID`. Solids (ice, fruit, mint) are manual steps; they never go into a bay.
* `INGREDIENT.g_per_ml` is the density, so the scale weight can be turned into ml. See [pour stop by weight](pour-stop-by-weight).
* `RECIPE_INGREDIENT.quantity` is ml for liquids and pieces for solids. `position` is the order of the steps.
* A recipe "with alcohol" is one with at least one `ALCOHOLIC` ingredient; there is no extra flag.
* `BAY` (1 to 12) says what each bay holds and roughly how much is left. Every pour subtracts what the scale measured.
* A recipe can only be made when every liquid is in a bay with enough left.

Implementation: `backend/cwjh/models.py`. A fresh database gets a few sample recipes from `backend/cwjh/seed.py`.
