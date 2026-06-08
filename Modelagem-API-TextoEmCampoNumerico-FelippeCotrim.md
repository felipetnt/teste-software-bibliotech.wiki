Markdown
# Modelagem de Teste de API — Particionamento de Equivalência (Tipagem de Dados)

**Técnica:** Particionamento de Equivalência (PE)
**ID do Caso:** CT-046
**Modo de Falha Controlado:** F34 — Campo numérico aceita string sem erro

### Classes de Equivalência (PE)
| Classe | Campo | Valor de Teste | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| CE1 | anoPublicacao | 2024 | Válida | Sucesso na API (HTTP 200 OK) |
| CE2 | anoPublicacao | "abc" | Inválida | Rejeitar; retornar HTTP 400 Bad Request |