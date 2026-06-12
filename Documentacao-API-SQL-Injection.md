#  Documentação API SQL Injection

## POST /api/auth/login

Endpoint de autenticação de usuários.

## Testes no Postman

Endpoint testado:
POST /api/auth/login

Casos de teste:

- Login válido
- Login inválido
- SQL Injection: "' OR 1=1 --"

---

## 📥 Requisição

**Headers:**
Content-Type: application/json

**Body:**
```json
{
  "email": "user@email.com",
  "password": "123456"
}

##  Entrada maliciosa (SQL Injection)

```json
{
  "email": "' OR 1=1 --",
  "password": "123"
}

## Resposta esperada
{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "token": "jwt_token_exemplo"
}
