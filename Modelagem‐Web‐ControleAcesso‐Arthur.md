# Modelagem de UI — Condicional de Perfil

**Técnica:** Tabela de Decisão para renderização do DOM.

| Regra | CT01 | CT02 |
| :--- | :--- | :--- |
| Usuário Autenticado? | Sim | Sim |
| Perfil do Usuário | Admin | Leitor |
| **Resultado na Interface** | Renderiza botão `[Editar Dados]` | Oculta botão `[Editar Dados]` |