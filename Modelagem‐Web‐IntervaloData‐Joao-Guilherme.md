# Modelagem de Teste Web — Particionamento de Equivalência (Filtro de Datas)

**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso:** CT-010  
**Teste de referência:** T05 / R4 — Intervalo de datas no relatório  

### Estrutura de Cenários na Interface
* **Cenário Válido (CE1):** Preencher "Data Inicial" menor ou igual à "Data Final" (Ex: Início: 01/06/2026, Fim: 02/06/2026). Esperado: Botão "Gerar Relatório" fica habilitado.
* **Cenário Inválido (CE2):** Preencher "Data Inicial" maior que a "Data Final" (Ex: Início: 10/06/2026, Fim: 01/06/2026). Esperado: Exibir mensagem "Intervalo inválido" e travar submissão.