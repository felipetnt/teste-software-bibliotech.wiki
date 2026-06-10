Markdown
# Modelagem de Teste de API — Particionamento de Equivalência

**Endpoint:** `GET /api/usuarios/{id}/dados_sensiveis`
**Técnica:** Particionamento de Equivalência (Perfis de Acesso)

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | Acesso Autorizado | Usuário ADMIN acessa dados de outro usuário | 200 OK — Dados retornados |
| P2 | Acesso Não Autorizado | Usuário LEITOR acessa dados de outro usuário | 403 Forbidden — Acesso negado |