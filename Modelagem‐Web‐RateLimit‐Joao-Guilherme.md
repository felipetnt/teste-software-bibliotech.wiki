# Modelagem de Teste Web — Análise de Valor de Borda (Rate Limit)

**Técnica:** Análise de Valor de Borda (AVB)  
**ID do Caso:** CT-024  
**Modo de falha controlado:** F18 — API sem rate limiting  

### Fronteira de Requisições por Minuto (Limite de 100)
* **Cenário de Borda Válido (99 e 100 requisições):** API processa e retorna dados.
* **Cenário de Estouro (101 requisições):** A requisição de número 101 deve receber HTTP 429 Too Many Requests e a interface deve renderizar tela de espera.