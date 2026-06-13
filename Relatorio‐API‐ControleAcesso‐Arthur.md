# Relatório de Execução — Controle de Acesso por Permissão

**Ambiente:** Postman (Localhost)
**Resumo:** 2 testes executados | 2 Aprovados | 0 Reprovados.

**Evidência (CT02 - Usuário Leitor tentando acessar dados de Admin):**
* **Status Code Obtido:** `403 Forbidden`
* **Body Obtido:**
```json
{
  "status": "erro",
  "mensagem": "Privilégios insuficientes para visualizar este recurso."
}