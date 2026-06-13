# Modelagem de Teste de API — Particionamento de Equivalência (Formato de E-mail)

**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso:** CT-006  
**Teste de referência:** TF05 — Formato de e-mail no cadastro  
**Modo de falha controlado:** F05 — E-mail com formato inválido aceito no cadastro  

### Pré-condições
* O microsserviço de gerenciamento de usuários está ativo e acessível localmente.

### Descrição Detalhada das Partições de Equivalência (PE)

O campo `email` no momento do cadastro deve ser validado sintaticamente de acordo com as normas da especificação RFC 5322. O domínio do campo é dividido nas seguintes classes de equivalência:

1. **CE1 — Formato de E-mail Válido (Classe Válida)**:
   * **Regra**: E-mails contendo identificador local, o caractere `@` e um domínio válido, separados sem caracteres restritos ou espaços.
   * **Valores de Teste Recomendados**: `joao.valido@email.com`, `user123@provedor.co.uk`, `leitor_tech@bibliotech.org`.
   * **Comportamento Esperado**: API aceita o formato, prossegue para o processamento de cadastro e retorna HTTP 201 Created.

2. **CE2 — Formato Sem Delimitador `@` (Classe Inválida)**:
   * **Regra**: E-mails que não apresentam o caractere `@` separando a parte local e o domínio.
   * **Valores de Teste Recomendados**: `joaoemail.com`, `leitor.bibliotech.com`, `adminsemarromba`.
   * **Comportamento Esperado**: API rejeita e retorna HTTP 400 Bad Request com erro de formato de e-mail.

3. **CE3 — Formato Sem Identificador Local (Classe Inválida)**:
   * **Regra**: E-mails que iniciam com o caractere `@`, omitindo o nome do usuário local.
   * **Valores de Teste Recomendados**: `@email.com`, `@provedor.com.br`, `@bibliotech.org`.
   * **Comportamento Esperado**: API rejeita e retorna HTTP 400 Bad Request.

4. **CE4 — Formato Sem Domínio (Classe Inválida)**:
   * **Regra**: E-mails contendo a parte local e o `@`, mas com o domínio vazio ou incompleto.
   * **Valores de Teste Recomendados**: `joao@`, `leitor.usuario@`, `admin@.com`.
   * **Comportamento Esperado**: API rejeita e retorna HTTP 400 Bad Request.

5. **CE5 — Formato Com Caracteres Especiais Proibidos (Classe Inválida)**:
   * **Regra**: E-mails contendo espaços vazios, múltiplos pontos consecutivos ou caracteres inválidos (como parênteses).
   * **Valores de Teste Recomendados**: `joao filho@email.com`, `joao(teste)@email.com`, `joao..email@email.com`.
   * **Comportamento Esperado**: API rejeita e retorna HTTP 400 Bad Request.

---

### Tabela de Execução de Testes PE

| Classe | Descrição | Valores de Teste | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CE1** | Formato Válido | `joao.valido@email.com`, `user123@provedor.co.uk` | Válida | Sucesso; prosseguir para o cadastro (HTTP 201) |
| **CE2** | Sem caractere `@` | `joaoemail.com`, `leitor.bibliotech.com` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |
| **CE3** | Sem identificador local | `@email.com`, `@bibliotech.org` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |
| **CE4** | Sem domínio do host | `joao@`, `leitor.usuario@` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |
| **CE5** | Caracteres inválidos/espaços | `joao filho@email.com`, `joao..email@email.com` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |

### Passos de Execução
1. Enviar uma requisição POST para `/api/usuarios/cadastro` preenchendo o campo `email` com os valores definidos em cada uma das classes de equivalência.
2. Capturar as respostas JSON emitidas pela API e verificar se o código de status HTTP condiz com o esperado.