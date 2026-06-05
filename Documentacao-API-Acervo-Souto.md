# Documentação da API — Filtros de Segurança do Acervo

### **GET /api/livros/restritos**
Endpoint para consulta de obras com classificação e restrição de acesso por perfil no BiblioTech.

### Requisição (Request)
* **Headers:**
  `Authorization: Bearer <TOKEN_SOUTO>`

### Respostas da API (Responses)

#### **200 OK — Itens autorizados retornados**
```json
{
  "status": "sucesso",
  "dados": [ { "id": 1, "titulo": "Livro Público" } ]
}
403 Forbidden — Tentativa de acesso sem escopo de privilégio
JSON
{
  "status": "erro",
  "mensagem": "Acesso negado para este perfil de usuário",
  "codigoErro": "PERMISSAO_PARCIAL_NEGADA"
}