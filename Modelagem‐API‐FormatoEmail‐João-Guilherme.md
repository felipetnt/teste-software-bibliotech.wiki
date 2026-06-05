# Modelagem de Teste de API — Particionamento de Equivalência (Formato de E-mail)

**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso:** CT-006  
**Teste de referência:** TF05 — Unicidade de e-mail no cadastro  
**Modo de falha controlado:** F05 — E-mail duplicado/inválido aceito no cadastro  

### Pré-condições
* O microsserviço de gerenciamento de usuários está ativo e acessível localmente.

### Dados de Entrada (Partições de Equivalência)

| Classe | Campo | Valor de Teste | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CE1** | email | `joao.valido@email.com` | Válida | Aceitar string; prosseguir para o hash de senha |
| **CE2** | email | `joaoemail.com` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |
| **CE3** | email | `@email.com` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |

### Passos de Execução
1. Enviar uma requisição POST para o endpoint `/api/usuarios/cadastro`.
2. Alterar o campo `email` alternando entre as classes CE1, CE2 e CE3.
3. Validar se o status code de retorno condiz com o esperado.