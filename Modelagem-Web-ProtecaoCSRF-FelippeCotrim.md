# Modelagem de Teste Web — Tabela de Decisão (Validação de Token CSRF)

**Técnica:** Tabela de Decisão (TD)
**ID do Caso:** CT-048
**Modo de Falha Controlado:** F29 — Formulários sem proteção CSRF

### Tabela de Decisão
| Condições / Ações | Regra 1 (Requisição Legítima) | Regra 2 (Ataque Cross-Site) |
| :--- | :---: | :---: |
| C1 — Token CSRF válido está presente na submissão? | S | N |
| A1 — Processar a requisição e salvar dados | ✓ | ✗ |
| A2 — Bloquear operação e retornar HTTP 403 Forbidden | ✗ | ✓ |