#  API de Autenticação - SQL Injection

Esta API tem como objetivo demonstrar um sistema simples de autenticação de usuários com foco em uma vulnerabilidade de SQL Injection.

O projeto mostra como a falha acontece e como pode ser corrigida.

---

#  Login (POST /api/auth/login)

##  Descrição

Endpoint responsável pela autenticação de usuários.

---

##  Request

```json
{
  "email": "user@email.com",
  "password": "123456"
}