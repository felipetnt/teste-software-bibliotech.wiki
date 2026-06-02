# Modelagem de Teste Web — Tabela de Decisão (Campos Obrigatórios)

**Técnica:** Tabela de Decisão (TD)  
**ID do Caso:** CT-035  
**Teste de referência:** T03 / R2 — Cadastro completo de usuário  

### Tabela de Decisão

| Condição / Regra | R1 | R2 |
| :--- | :---: | :---: |
| C1 — Nome, E-mail e Senha preenchidos? | S | N |
| **A1 — Realizar cadastro com sucesso** | S | N |
| **A2 — Exibir alerta de campo obrigatório** | N | S |