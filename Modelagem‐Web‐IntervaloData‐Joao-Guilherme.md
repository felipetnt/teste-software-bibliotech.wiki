# Modelagem de Teste Web — Particionamento de Equivalência (Filtro de Datas)

**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso:** CT-010  
**Teste de referência:** T05 / R4 — Intervalo de datas no relatório  
**Modo de falha controlado:** F10 — Filtro de relatório permite data inicial posterior à data final  

### Descrição Detalhada das Partições de Equivalência (PE)

O formulário de geração de relatórios de auditoria exige a especificação de um intervalo cronológico de datas. O domínio de entrada para o par de campos "Data Inicial" e "Data Final" é particionado em duas classes:

1. **CE1 — Intervalo de Datas Válido (Classe Válida)**:
   * **Regra**: A "Data Inicial" informada deve ser cronologicamente anterior ou exatamente igual à "Data Final".
   * **Valores de Teste Recomendados**:
     * Par A: Início `01/06/2026` | Fim `02/06/2026` (Data inicial anterior)
     * Par B: Início `15/06/2026` | Fim `15/06/2026` (Datas idênticas)
     * Par C: Início `01/01/2025` | Fim `31/12/2025` (Intervalo longo)
   * **Comportamento Esperado na Interface**: O botão "Gerar Relatório" fica habilitado para clique e a submissão do formulário prossegue sem erros.

2. **CE2 — Intervalo de Datas Inválido / Invertido (Classe Inválida)**:
   * **Regra**: A "Data Inicial" informada é cronologicamente posterior à "Data Final" (data de início depois da data de fim).
   * **Valores de Teste Recomendados**:
     * Par A: Início `10/06/2026` | Fim `01/06/2026` (Inversão simples)
     * Par B: Início `31/12/2026` | Fim `01/01/2026` (Inversão anual)
   * **Comportamento Esperado na Interface**: O botão "Gerar Relatório" fica desabilitado e a interface exibe a mensagem de validação "A data inicial não pode ser maior que a data final".

---

### Tabela de Execução de Testes PE

| Classe | Descrição | Valores de Teste (Início / Fim) | Tipo | Resultado Esperado na Interface |
| :--- | :--- | :--- | :--- | :--- |
| **CE1** | Data Inicial <= Data Final | Início: `01/06/2026` \| Fim: `02/06/2026`<br>Início: `15/06/2026` \| Fim: `15/06/2026` | Válida | Botão "Gerar Relatório" habilitado; submissão aceita. |
| **CE2** | Data Inicial > Data Final | Início: `10/06/2026` \| Fim: `01/06/2026`<br>Início: `31/12/2026` \| Fim: `01/01/2026` | Inválida | Botão desabilitado; exibe erro "A data inicial não pode ser maior que a data final". |

### Passos de Execução
1. Acessar o módulo de relatórios no painel administrativo do BiblioTech.
2. Inserir no seletor de datas os valores da classe **CE1**. Clicar em "Gerar Relatório" e validar a geração.
3. Limpar os campos e inserir os valores da classe **CE2**. Validar se o botão de envio é travado e o alerta de intervalo inválido é exibido.