# Modelagem de Teste de API — Análise de Valor de Borda (Overflow Numérico)

**Técnica:** Análise de Valor de Borda (AVB)
**ID do Caso:** CT-044
**Modo de Falha Controlado:** F26 — Campo numérico aceita valor muito grande (overflow)

### Fronteiras Numéricas (Limite de Inteiro de 32-bit: 2.147.483.647)
| Classe/Borda | Campo | Valor de Teste | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| Limite Exato | quantidade | 2147483647 | Válida | Sucesso; processar valor (HTTP 200 OK) |
| Borda Externa | quantidade | 2147483648 | Inválida | Rejeitar; retornar HTTP 400 Bad Request |