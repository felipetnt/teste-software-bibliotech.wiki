# Modelagem de Teste de API — Particionamento de Equivalência (Senha)

**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso:** CT-001  
**Teste de referência:** TF01 — Validação de complexidade de senha  
**Modo de falha controlado:** F01 — Senha aceita sem validação de complexidade  

### Pré-condições
* O serviço de autenticação do BiblioTech está ativo.
* Não existem usuários cadastrados com o e-mail de teste.

### Dados de Entrada (Partições de Equivalência)

| Classe | Campo | Valor de Teste | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CE1** | senha | `Senha@123` | Válida | Aceitar registro; retornar HTTP 201 Created |
| **CE2** | senha | `senhafraca` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |
| **CE3** | senha | `Ab1!` | Inválida | Rejeitar; indicar mínimo de 8 caracteres (HTTP 400) |

### Passos de Execução
1. Enviar uma requisição POST contendo os payloads de teste estruturados no body.
2. Capturar a resposta JSON emitida pela API.