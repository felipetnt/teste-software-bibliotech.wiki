# Modelagem de Teste Web — Análise de Valor de Borda (Encoding de Relatórios)

**Técnica:** Análise de Valor de Borda (AVB) | ID do Caso: CT-019  
**Modo de Falha Controlado:** F12 — Exportação PDF falha em caracteres especiais  

### Fronteiras de Strings de Teste
* **Borda Alfanumérica (Texto Puro):** Válida.
* **Borda Estendida (ç, ã, ê, €, R$):** Limite crítico de encoding. Deve renderizar os glifos gráficos perfeitamente sem corromper o arquivo PDF final.