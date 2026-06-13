# Modelagem de Teste de API — Particionamento de Equivalência (Unicidade de E-mail)

**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso:** CT-002  
**Teste de referência:** TF05 — Unicidade de e-mail no cadastro  
**Modo de falha controlado:** F05 — E-mail duplicado aceito no cadastro  

### Pré-condições
* O banco de dados do BiblioTech possui os seguintes e-mails previamente registrados: `ja_cadastrado@email.com`, `operador.ativo@bibliotech.com`.

### Descrição Detalhada das Partições de Equivalência (PE)

O campo `email` no momento do cadastro de novos usuários deve ser verificado em relação à base de dados existente. O domínio é dividido em:

1. **CE1 — E-mail Não Cadastrado / Inexistente (Classe Válida)**:
   * **Regra**: Endereço de e-mail sintaticamente válido que não possui qualquer registro de conta associada na base de dados do sistema.
   * **Valores de Teste Recomendados**: `novo.usuario@email.com`, `leitor.novo@bibliotech.com.br`, `admin.teste@provedor.org`.
   * **Comportamento Esperado**: API aceita o e-mail, realiza o registro e retorna HTTP 201 Created.

2. **CE2 — E-mail Já Cadastrado / Duplicado (Classe Inválida)**:
   * **Regra**: Endereço de e-mail válido que pertence a uma conta já cadastrada no sistema.
   * **Valores de Teste Recomendados**: `ja_cadastrado@email.com`, `operador.ativo@bibliotech.com`.
   * **Comportamento Esperado**: API rejeita o registro, impede a duplicação na base e retorna HTTP 409 Conflict.

---

### Tabela de Execução de Testes PE

| Classe | Descrição | Valores de Teste | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CE1** | E-mail Inexistente na Base | `novo.usuario@email.com`, `leitor.novo@bibliotech.com.br` | Válida | Sucesso no cadastro; retornar HTTP 201 Created |
| **CE2** | E-mail Duplicado na Base | `ja_cadastrado@email.com`, `operador.ativo@bibliotech.com` | Inválida | Rejeitar; retornar HTTP 409 Conflict |

### Passos de Execução
1. Enviar uma requisição POST para o endpoint `/api/usuarios/cadastro` contendo no body o e-mail da classe **CE1**. Confirmar o status HTTP 201.
2. Enviar nova requisição POST tentando cadastrar o e-mail da classe **CE2** (e-mail já presente nas pré-condições ou cadastrado no passo 1). Confirmar se a API bloqueia a criação retornando HTTP 409.