# Modelagem de Teste Web — Tabela de Decisão (Campos Obrigatórios de Cadastro)

**Técnica:** Tabela de Decisão (TD)  
**ID do Caso:** CT-035  
**Teste de referência:** T03 / R2 — Cadastro completo de usuário  
**Modo de falha controlado:** F02 — Criação de conta sem preenchimento de campos obrigatórios  

---

### 1. Descrição Detalhada das Condições e Ações

A Tabela de Decisão modela o comportamento do formulário de criação de conta no BiblioTech com base no preenchimento dos três campos obrigatórios (Nome, E-mail e Senha).

#### Condições (Entradas):
* **C1 — Nome preenchido?**: Verifica se o campo "Nome Completo" contém caracteres inseridos pelo usuário.
* **C2 — E-mail preenchido?**: Verifica se o campo "E-mail" contém caracteres inseridos pelo usuário.
* **C3 — Senha preenchida?**: Verifica se o campo "Senha" contém caracteres inseridos pelo usuário.

#### Ações (Resultados):
* **A1 — Realizar cadastro com sucesso**: O sistema submete o formulário, cadastra a conta e redireciona ao painel.
* **A2 — Exibir alerta de Nome Obrigatório**: A interface destaca o campo Nome com aviso em vermelho.
* **A3 — Exibir alerta de E-mail Obrigatório**: A interface destaca o campo E-mail com aviso em vermelho.
* **A4 — Exibir alerta de Senha Obrigatória**: A interface destaca o campo Senha com aviso em vermelho.

---

### 2. Tabela de Decisão Completa (Todas as 8 Combinações)

| Condições / Ações | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **C1** — Nome preenchido? | S | S | S | S | N | N | N | N |
| **C2** — E-mail preenchido? | S | S | N | N | S | S | N | N |
| **C3** — Senha preenchida? | S | N | S | N | S | N | S | N |
| **Ações** | | | | | | | | |
| **A1** — Realizar cadastro com sucesso | X | - | - | - | - | - | - | - |
| **A2** — Exibir alerta de Nome Obrigatório | - | - | - | - | X | X | X | X |
| **A3** — Exibir alerta de E-mail Obrigatório | - | - | X | X | - | - | X | X |
| **A4** — Exibir alerta de Senha Obrigatória | - | X | - | X | - | X | - | X |

---

### 3. Legenda dos Símbolos

* **S**: Sim (Condição atendida/verdadeira).
* **N**: Não (Condição não atendida/falsa).
* **X**: Ação executada (Efeito ativado).
* **-**: Ação não executada (Efeito inativo/ignorado).

---

### Passos de Execução
1. Acessar a tela de registro de nova conta do BiblioTech.
2. Executar 8 rodadas de testes preenchendo ou deixando em branco os campos Nome, E-mail e Senha exatamente como definido nas colunas de regras (R1 a R8).
3. Verificar na tela se os alertas corretos (A2, A3, A4) ou o sucesso de cadastro (A1) ocorrem de forma precisa para cada combinação.