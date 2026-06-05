```markdown
# Modelagem de Teste Web — Tabela de Decisão (Controle de Visualização)

**Técnica:** Tabela de Decisão (TD)  
**ID do Caso:** CT-039  
**Teste de referência:** TF20 — Controle de acesso a dados por permissão  

### Tabela de Decisão

| Condição / Regra | Perfil Comum | Perfil Supervisor |
| :--- | :---: | :---: |
| C1 — Usuário possui tag de visualizador restrito? | S | N |
| **A1 — Ocultar botão "Gerar Relatório de Auditoria"** | ✓ | ✗ |
| **A2 — Liberar acesso total ao painel** | ✗ | ✓ |