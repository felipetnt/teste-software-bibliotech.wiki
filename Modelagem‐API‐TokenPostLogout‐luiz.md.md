# Modelagem de Teste de API — Particionamento de Equivalência (Lista Negra de Tokens)

**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso:** CT-004  
**Modo de Falha Controlado:** F04 — Token JWT aceito após logout  

### Classes de Equivalência (PE)
| Classe | Estado do Token | Valor de Teste | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| CE1 | Token Ativo | Bearer jwt_ativo_123 | Válida | Permitir acesso (HTTP 200 OK) |
| CE2 | Token Revogado | Bearer jwt_descartado_456 | Inválida | Rejeitar; retornar HTTP 401 Unauthorized |