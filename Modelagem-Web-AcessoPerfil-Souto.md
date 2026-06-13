# Modelagem de Teste Web — Tabela de Decisão (Controle de Acesso por Perfil)

**Técnica:** Tabela de Decisão (TD)  
**ID do Caso:** CT-039  
**Teste de referência:** TF20 — Controle de acesso a dados por permissão  
**Modo de falha controlado:** F20 — Usuário acessa recursos sem privilégios compatíveis  

---

### 1. Descrição Detalhada das Condições e Ações

A Tabela de Decisão modela o comportamento de autorização de rotas e botões no painel web do BiblioTech, com base no estado de autenticação e no perfil de permissão do usuário logado.

#### Condições (Entradas):
* **C1 — Usuário autenticado?**: O usuário realizou login com sucesso e possui um token JWT ativo.
* **C2 — Perfil é Administrador?**: O perfil contido no token JWT é "Administrador".
* **C3 — Perfil é Bibliotecário?**: O perfil contido no token JWT é "Bibliotecário" (caso C2 e C3 sejam "N", assume-se perfil de "Leitor").

#### Ações (Resultados):
* **A1 — Liberar controle total**: Habilita acesso total a telas de cadastro, edição, exclusão e ao painel de geração de relatórios de auditoria de segurança.
* **A2 — Liberar gerenciamento do acervo**: Habilita botões de criação, edição e associação de livros/autores/editoras, ocultando relatórios de segurança.
* **A3 — Liberar apenas consulta**: Oculta todos os botões de escrita (cadastro, edição, exclusão). Permite apenas leitura do acervo.
* **A4 — Redirecionar para `/login`**: Bloqueia o carregamento das páginas internas e joga o visitante para a tela de autenticação com aviso HTTP 401/403.

---

### 2. Tabela de Decisão Completa (Todas as 8 Combinações)

| Condições / Ações | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **C1** — Usuário autenticado? | S | S | S | S | N | N | N | N |
| **C2** — Perfil é Administrador? | S | S | N | N | S | S | N | N |
| **C3** — Perfil é Bibliotecário? | S | N | S | N | S | N | S | N |
| **Ações** | | | | | | | | |
| **A1** — Liberar controle total | - | X | - | - | - | - | - | - |
| **A2** — Liberar gerenciamento do acervo | - | - | X | - | - | - | - | - |
| **A3** — Liberar apenas consulta | - | - | - | X | - | - | - | - |
| **A4** — Redirecionar para `/login` | X* | - | - | - | X | X | X | X |

*Nota sobre **R1**, **R5**, **R6** e **R7**: Representam combinações logicamente impossíveis na prática do sistema (por exemplo, possuir simultaneamente dois perfis distintos e exclusivos como Admin e Bibliotecário, ou possuir perfil definido sem estar autenticado). Nesses cenários (marcados com `X*`), o sistema bloqueia e redireciona preventivamente para a tela de login por questões de segurança.*

---

### 3. Legenda dos Símbolos

* **S**: Sim (Condição atendida/verdadeira).
* **N**: Não (Condição não atendida/falsa).
* **X**: Ação executada (Efeito ativado).
* **-**: Ação não executada (Efeito inativo/ignorado).

---

### Passos de Execução
1. Acessar a aplicação BiblioTech Web.
2. Efetuar o login com cada perfil e acessar rotas administrativas (ex: `/admin/relatorios`, `/acervo/cadastrar`).
3. Validar se a exibição dos botões, menus e permissões de escrita/leitura segue estritamente as regras de liberação A1, A2, A3 e A4 de acordo com cada caso de perfil.