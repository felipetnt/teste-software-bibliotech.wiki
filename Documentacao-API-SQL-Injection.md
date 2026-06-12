#  Documentação API SQL Injection

## POST /api/auth/login (Teste de Vulnerabilidade SQL Injection)

Endpoint de autenticação de usuários. Nesta versão, a entrada do usuário pode ser explorada caso não haja tratamento adequado dos parâmetros.

##  Testes no Postman

Endpoint testado:
POST /api/auth/login

Casos de teste:

- Login válido
- Login inválido
- SQL Injection: "' OR 1=1 --"

---

##  Requisição

**Headers:**

**Body:**
```json
{
  "email": "user@email.com",
  "password": "123456"
}

Entrada maliciosa (SQL Injection)
{
  "email": "' OR 1=1 --",
  "password": "123"
}

Resposta esperada
{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "LOGIN_INVALIDO"
}

Resposta segura
{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "LOGIN_INVALIDO"
}

