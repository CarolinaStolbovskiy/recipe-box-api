# Security baseline - recipe-box-api

- [2026-12-21] Anonymous GET http://127.0.0.1:8000/recipes → 200 OK, returns all recipes including is_public=false items.
- [2026-12-21] Anonymous PATCH http://127.0.0.1:8000/recipes/1 → 200 OK, updates recipe title; follow-up GET shows "Updated Shakshuka".
- [2026-12-21] Anonymous DELETE http://127.0.0.1:8000/recipes/2 → 204 No Content; follow-up GET /recipes/2 → 404 "recipe not found".