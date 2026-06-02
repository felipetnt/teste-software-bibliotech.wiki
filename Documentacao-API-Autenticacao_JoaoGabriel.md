# Documentação da API — Registro de Credenciais de Segurança

### **POST /api/auth/register**
Efetua o cadastro inicial do perfil de acesso no sistema de gerenciamento de acervo.

### Requisição (Request)
* **Headers:**
  `Content-Type: application/json`

* **Body (JSON):**
```json
{
  "email": "string",
  "senha": "string"
}