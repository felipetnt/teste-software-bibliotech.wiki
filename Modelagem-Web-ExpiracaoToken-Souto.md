# Modelagem de Teste Web — Análise de Valor de Borda (Expiração de Token)

**Técnica:** Análise de Valor de Borda (AVB)  
**ID do Caso:** CT-026  
**Teste de referência:** TF22 — Rejeição de token expirado  
**Modo de falha controlado:** F22 — Token expirado não é rejeitado pela API  

### Fronteira Temporal do Token JWT (Validade de Borda)
* **Segundo Limite (Ativo):** Realizar a requisição no tempo limite de validade do token. (Esperado: Resposta com sucesso).
* **Segundo Seguinte (Expirado):** Realizar a requisição exatamente 1 segundo após a validade do token. (Esperado: Interceptação automatizada da interface redirecionando o leitor para o `/login` com aviso HTTP 401).