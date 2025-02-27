```mermaid
---
title: Cocktails
---
erDiagram
    RECIPE {
        string id
        string name
        string base64Image
    }
   RECIPE |o -- o| RECIPE_INGREDIENT : has
   RECIPE_INGREDIENT {
        string recipe_id
        string ingredient_id
        uint quantity
    }
    INGREDIENT |o -- o| RECIPE_INGREDIENT : has
    INGREDIENT {
        string id
        string name
        string base64Image
        enum type
    }
```