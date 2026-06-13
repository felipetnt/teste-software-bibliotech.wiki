# Documentação da API — Validador de Tipagem e Overflow Numérico

* **Endpoint:** `POST /api/estoque/atualizar`
* **Headers:** `Content-Type: application/json`
* **Body (JSON):**
```json
{
  "idProduto": "string",
  "quantidade": "long"
}