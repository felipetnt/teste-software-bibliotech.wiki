## 1. Teste de API: Validação de Campos Obrigatórios Vazios no Cadastro

### A. Modelagem do Teste (Partição de Equivalência)
* **ID do Caso:** CT-034
* **Teste de Referência:** TF06 — Submissão de formulário com campos obrigatórios vazios
* **Modo de Falha Controlado:** F06 — Campos obrigatórios aceitos em branco

#### Partições de Equivalência — Campos Obrigatórios
| Classe | Campo Modificado | Valor de Teste | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CE1** | Todos | Preenchidos Corretamente | Válida | Aceitar registro; retornar HTTP 201 Created |
| **CE2** | `email` | `""` (vazio) | Inválida | Rejeitar; retornar HTTP 400 Bad Request |
| **CE3** | `senha` | `null` (nulo) | Inválida | Rejeitar; retornar HTTP 400 Bad Request |

---

### B. Documentação do Endpoint
* **Endpoint:** `POST /api/usuarios/cadastro`
* **Descrição:** Intercepta e valida se todos os dados mandatórios foram devidamente enviados no corpo da requisição, impedindo registros corrompidos no banco de dados.

#### Requisição (Request)
* **Headers:**
  ```http
  Content-Type: application/json