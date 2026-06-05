# Documentação da API — Cadastro de Usuários (Endpoint Base)

Este endpoint é responsável pela criação de novas contas e validação de dados no ecossistema do BiblioTech.

---

### 📥 Requisição (Request)

* **Método HTTP:** `POST`
* **Endpoint:** `/api/usuarios/cadastro`
* **Headers:**
```http
  Content-Type: application/json
Estrutura do Body (JSON):
{
  "email": "string",
  "senha": "string",
  "dataNascimento": "YYYY-MM-DD"
}
📤 Respostas da API (Responses)
201 Created — Usuário registrado com sucesso
Retornado quando os dados passam em todas as validações de formato e segurança.

{
  "status": "sucesso",
  "mensagem": "Registrado com sucesso",
  "dados": {
    "idUsuario": "cc76-joao-889a",
    "email": "joao.valido@email.com"
  }
}
400 Bad Request — Erro de validação de formato
Retornado especificamente quando o formato do e-mail inserido é inválido.

{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO"
}