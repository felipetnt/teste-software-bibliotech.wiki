# Documentação da API — Validador Estrito de Tipagem de Dados

* **Endpoint:** `POST /api/livros/cadastrar`
* **Resposta Mapeada para Erro de Tipo (400 Bad Request):**
```json
{
  "status": "erro",
  "mensagem": "Tipo de dado inválido enviado para o campo numérico",
  "codigoErro": "TIPAGEM_INVALIDA_STRING"
}