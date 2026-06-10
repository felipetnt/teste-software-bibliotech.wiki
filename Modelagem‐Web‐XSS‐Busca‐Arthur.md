# Modelagem de Teste Web — Tabela de Decisão (Segurança)

**Tela:** Acervo / Busca
**Foco:** Impedir execução de scripts maliciosos (Cross-Site Scripting).

| Regra / Condição | CT01 | CT02 |
| :--- | :--- | :--- |
| Termo inserido contém caracteres normais? | Sim | Não |
| Termo inserido contém tags `<script>`? | Não | Sim |
| **Ação Esperada (UI)** | Listar livros filtrados | Sanitizar texto na tela. Não renderizar alerta. |