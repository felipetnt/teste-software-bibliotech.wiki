# Modelagem de Teste Web — Partição de Equivalência (Segurança)

**Tela:** Login
**Foco:** Bypass de autenticação via SQL Injection pelo Front-end.

| Índice | Entrada no campo Email | Entrada no campo Senha | Resultado Esperado na Interface |
| :--- | :--- | :--- | :--- |
| P1 | `usuario@valido.com` | `senha123` | Redirecionamento para a Home |
| P2 | `admin@email.com' OR '1'='1` | `qualquer` | Mensagem de erro: "Credenciais Inválidas" |