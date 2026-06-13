# Modelagem de Teste Web — Tabela de Decisão (Tratamento de Dados Vazios na UI)

**Técnica:** Tabela de Decisão (TD) | ID do Caso: CT-035  
**Modo de Falha Controlado:** F35 — Relatório gerado com campos nulos exibe exceção  

### Tabela de Decisão
| Condições / Ações | Regra 1 (Dado Preenchido) | Regra 2 (Dado Nulo no Banco) |
| :--- | :---: | :---: |
| C1 — O campo possui valor válido? | S | N |
| A1 — Exibir o valor original na tabela | ✓ | ✗ |
| A2 — Substituir por "N/A" ou "—" sem quebrar a UI | ✗ | ✓ |