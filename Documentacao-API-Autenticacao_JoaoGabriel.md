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

Respostas da API (Responses)
201 Created — Conta criada


{
  "status": "sucesso",
  "mensagem": "Cadastro realizado com sucesso"
}

400 Bad Request — Senha Fraca


{
  "status": "erro",
  "mensagem": "A senha não atende aos critérios mínimos de complexidade",
  "codigoErro": "COMPLEXIDADE_SENHA_INSUBMISSIVEL"
}
