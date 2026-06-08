Markdown
# Relatório de Execução de Testes — Overflow em Campo Numérico (CT-044)

* **Ferramenta:** Postman Runner | Ambiente: Localhost | Status: APROVADO
* **Resultados:** Total: 2 | Aprovados: 2 | Reprovados: 0
* **Evidência do Erro Bloqueado (Response Body):**
```json
{
  "status": "erro",
  "mensagem": "Valor excede o limite máximo permitido para o campo",
  "codigoErro": "VALOR_NUMERICO_OVERFLOW"
}