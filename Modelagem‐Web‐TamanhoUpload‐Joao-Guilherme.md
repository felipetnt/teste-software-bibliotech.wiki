# Modelagem de Teste Web — Análise de Valor de Borda (Tamanho de Upload)

**Técnica:** Análise de Valor de Borda (AVB)  
**ID do Caso:** CT-020  
**Modo de falha controlado:** F23 — Upload sem limite de tamanho  

### Fronteiras de Tamanho (Limite de 5.0 MB)

| Borda | Valor do Tamanho | Tipo | Comportamento Esperado |
| :--- | :--- | :--- | :--- |
| **Borda Interna** | 4.9 MB | Válida | Permite upload sem restrições |
| **Limite Exato** | 5.0 MB | Válida | Permite upload sem restrições |
| **Borda Externa** | 5.1 MB | Inválida | Intercepta e exibe aviso de tamanho excedido |