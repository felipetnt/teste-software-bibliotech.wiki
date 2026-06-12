#  API de Autenticação - SQL Injection

Esta API demonstra um sistema de autenticação com foco em uma vulnerabilidade de SQL Injection.

O objetivo é mostrar como a falha acontece e como ela pode ser corrigida.

---

## Páginas

- Login - SQL Injection
- Registro de usuários
- Segurança e Correção

Login - SQL Injection

# 🔐 Login (POST /api/auth/login)

## 📥 Request

```json
{
  "email": "user@email.com",
  "password": "123456"
}