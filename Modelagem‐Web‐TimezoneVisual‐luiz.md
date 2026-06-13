# Modelagem de Teste Web — Tabela de Decisão (Ajuste de Relógio na UI)

**Técnica:** Tabela de Decisão (TD) | ID do Caso: CT-009  

| Condição / Regra | R1 | R2 |
| :--- | :---: | :---: |
| C1 — Parâmetro de localização ativo no navegador? | S | N |
| A1 — Exibir data convertida para o fuso do usuário | ✓ | ✗ |
| A2 — Exibir data padrão do servidor (UTC) | ✗ | ✓ |