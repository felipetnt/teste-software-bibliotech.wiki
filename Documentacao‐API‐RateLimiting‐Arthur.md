# Documentação da API — Autenticação (Rate Limiting)

**Endpoint:** `POST /login`
**Descrição:** Autentica o usuário no sistema. Possui proteção contra ataques de força bruta limitando a 100 tentativas por minuto por IP.

**Requisição (Headers e Body)**
* `Content-Type`: application/json
* `Body`: `{ "email": "usuario@email.com", "senha": "123" }`

**Respostas Esperadas**
* **200 OK:** `{ "status": "sucesso", "token": "jwt_token_aqui" }`
* **429 Too Many Requests:** ```json
{
  "status": "erro",
  "mensagem": "Muitas requisições. Tente novamente mais tarde.",
  "codigoErro": "RATE_LIMIT_EXCEDIDO"
}