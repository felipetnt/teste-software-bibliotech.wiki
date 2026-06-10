# Documentação da API — Controle de Acesso a Dados

**Endpoint:** `GET /api/usuarios/{id}/dados_sensiveis`
**Descrição:** Retorna os dados cadastrais sensíveis de um usuário. Exige token JWT de administrador.

**Requisição**
* `Headers`: `Authorization: Bearer <token_aqui>`

**Respostas Esperadas**
* **200 OK:** `{ "id": "123", "cpf": "000.000.000-00", "telefone": "9999-9999" }`
* **403 Forbidden:** `{ "status": "erro", "mensagem": "Privilégios insuficientes." }`