# Modelagem de Teste de API — Particionamento de Equivalência (Senha)

**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso:** CT-001  
**Teste de referência:** TF01 — Validação de complexidade de senha  
**Modo de falha controlado:** F01 — Senha aceita sem validação de complexidade  

### Pré-condições
* O serviço de autenticação do BiblioTech está ativo.
* Não existem usuários cadastrados com o e-mail de teste.

### Descrição Detalhada das Partições de Equivalência (PE)

O campo `senha` no cadastro e alteração de senha deve seguir regras estritas de complexidade. Com base nisso, o domínio de dados é dividido nas seguintes classes de equivalência (CE):

1. **CE1 — Senha Válida Completa (Classe Válida)**:
   * **Regra**: Senhas com comprimento entre 8 e 128 caracteres, contendo pelo menos uma letra maiúscula, uma letra minúscula, um dígito numérico e um caractere especial.
   * **Valores de Teste Recomendados**: `Senha@123`, `P@ssw0rd2026`, `L1vr0#Tech`.
   * **Comportamento Esperado**: API aceita o cadastro e retorna HTTP 201 Created.

2. **CE2 — Senha Curta (Classe Inválida)**:
   * **Regra**: Senhas com comprimento estritamente menor que 8 caracteres (independente dos outros critérios).
   * **Valores de Teste Recomendados**: `Ab1!`, `S@12`, `1234567`, `aB#4`.
   * **Comportamento Esperado**: API rejeita o cadastro e retorna HTTP 400 Bad Request com mensagem indicando comprimento insuficiente.

3. **CE3 — Senha Sem Letra Maiúscula (Classe Inválida)**:
   * **Regra**: Senhas com comprimento >= 8 caracteres contendo minúsculas, números e especiais, mas nenhuma letra maiúscula.
   * **Valores de Teste Recomendados**: `senhafraca@123`, `admin!2026`, `biblio_tech_99`.
   * **Comportamento Esperado**: API rejeita o cadastro e retorna HTTP 400 Bad Request com mensagem indicando ausência de letra maiúscula.

4. **CE4 — Senha Sem Letra Minúscula (Classe Inválida)**:
   * **Regra**: Senhas com comprimento >= 8 caracteres contendo maiúsculas, números e especiais, mas nenhuma letra minúscula.
   * **Valores de Teste Recomendados**: `SENHAFORTE@123`, `ADMIN!2026`, `BIBLIO_TECH_99`.
   * **Comportamento Esperado**: API rejeita o cadastro e retorna HTTP 400 Bad Request com mensagem indicando ausência de letra minúscula.

5. **CE5 — Senha Sem Dígito Numérico (Classe Inválida)**:
   * **Regra**: Senhas com comprimento >= 8 caracteres contendo maiúsculas, minúsculas e especiais, mas nenhum número.
   * **Valores de Teste Recomendados**: `SenhaEspecial@`, `BiblioTech#Pass`, `OnlyLetters!`.
   * **Comportamento Esperado**: API rejeita o cadastro e retorna HTTP 400 Bad Request com mensagem indicando ausência de número.

6. **CE6 — Senha Sem Caractere Especial (Classe Inválida)**:
   * **Regra**: Senhas com comprimento >= 8 caracteres contendo maiúsculas, minúsculas e números, mas sem nenhum caractere especial.
   * **Valores de Teste Recomendados**: `SenhaForte123`, `Bibliotech2026`, `UserAdmin99`.
   * **Comportamento Esperado**: API rejeita o cadastro e retorna HTTP 400 Bad Request com mensagem indicando ausência de caractere especial.

---

### Tabela de Execução de Testes PE

| Classe | Descrição | Valores de Teste | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CE1** | Senha Válida Completa | `Senha@123`, `P@ssw0rd2026` | Válida | Aceitar registro; retornar HTTP 201 |
| **CE2** | Senha Curta (< 8 chars) | `Ab1!`, `1234567` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |
| **CE3** | Sem Letra Maiúscula | `senhafraca@123`, `admin!2026` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |
| **CE4** | Sem Letra Minúscula | `SENHAFORTE@123`, `ADMIN!2026` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |
| **CE5** | Sem Dígito Numérico | `SenhaEspecial@`, `OnlyLetters!` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |
| **CE6** | Sem Caractere Especial | `SenhaForte123`, `Bibliotech2026` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |

### Passos de Execução
1. Enviar uma requisição POST para o endpoint de cadastro de usuário contendo os payloads estruturados no body com as senhas especificadas acima.
2. Capturar a resposta JSON emitida pela API e validar o código HTTP retornado e a mensagem de validação correspondente.