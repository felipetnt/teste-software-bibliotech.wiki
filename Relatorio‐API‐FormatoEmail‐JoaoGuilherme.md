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
}