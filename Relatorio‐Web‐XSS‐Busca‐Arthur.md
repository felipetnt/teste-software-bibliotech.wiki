# Relatório de Teste de Interface — Proteção XSS

**Ferramenta:** Robot Framework + SeleniumLibrary
**Logs Gerados:** `report.html`, `log.html` (Salvos no diretório de execuções).

**Resultados**
* **CT01 (Tentativa de XSS):** Aprovado.
* **Comportamento Obtido:** O Robot Framework inseriu o payload malicioso na barra de pesquisa. O sistema tratou a entrada como `string` (escapando os caracteres de HTML) e não executou o alerta. Nenhuma quebra de layout ocorreu.