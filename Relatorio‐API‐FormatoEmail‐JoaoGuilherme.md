```markdown
# Relatório de Execução de Testes — Validação de E-mail (CT-006)

### Endpoint testado
`POST /api/usuarios/cadastro`

### Resumo dos Resultados
* **Total de testes:** 2
* **Aprovados:** 2
* **Reprovados:** 0
* **Status:** APROVADO

### Evidência de Execução (Response Body do erro 400)
```json
{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-06-02T19:15:00Z"
} # Relatório de Execução de Testes de API — Formato de E-mail

Este relatório documenta a validação automatizada do cenário de erro **CT-006 (Formato de E-mail Inválido)** executado via Postman contra o Mock Server do sistema BiblioTech.

### 📋 Detalhes do Caso de Teste
* **Cenário:** Envio de payload com e-mail estruturado sem o caractere `@` e sem domínio válido.
* **Resultado Esperado:** Bloqueio na camada de controle com retorno HTTP 400 Bad Request.

---

### 💻 Evidência de Execução (Response Body)

O Mock Server processou a requisição e retornou o erro de validação esperado com sucesso:

```json
{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO"
}