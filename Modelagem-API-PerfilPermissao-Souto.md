# Modelagem de Teste de API — Particionamento de Equivalência (Permissões de Acesso)

**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso:** CT-011  
**Teste de referência:** TF33 — Listagem com permissão parcial  
**Modo de falha controlado:** F33 — Listagem exibe itens sem verificar permissão parcial  

### Descrição Detalhada das Partições de Equivalência (PE)

O sistema de controle de acesso (RBAC) do BiblioTech restringe o consumo de dados da API com base no perfil atribuído ao usuário logado. Os cenários de acesso a endpoints são divididos em duas classes:

1. **CE1 — Acesso Autorizado por Perfil (Classe Válida)**:
   * **Regra**: O perfil associado ao token JWT do usuário tem autorização formal para acessar o endpoint requisitado.
   * **Valores de Teste Recomendados**:
     * Cenário A: Perfil `Leitor` enviando GET `/api/livros` (acesso a acervo público).
     * Cenário B: Perfil `Bibliotecário` enviando POST `/api/livros` (acesso a cadastro do acervo).
     * Cenário C: Perfil `Administrador` enviando GET `/api/auditoria` (acesso total de auditoria).
   * **Comportamento Esperado**: API processa a solicitação e retorna HTTP 200 OK ou HTTP 201 Created com os dados do recurso.

2. **CE2 — Acesso Não Autorizado por Perfil Restrito (Classe Inválida)**:
   * **Regra**: O perfil associado ao token JWT do usuário possui privilégios de acesso inferiores aos exigidos pelo recurso solicitado.
   * **Valores de Teste Recomendados**:
     * Cenário A: Perfil `Leitor` enviando POST `/api/livros` (leitor tentando cadastrar livro).
     * Cenário B: Perfil `Bibliotecário` enviando GET `/api/auditoria` (bibliotecário tentando ler logs de infraestrutura).
     * Cenário C: Perfil `Leitor` enviando DELETE `/api/livros/123` (leitor tentando remover livro).
   * **Comportamento Esperado**: API intercepta a requisição, nega o acesso e retorna HTTP 403 Forbidden.

---

### Tabela de Execução de Testes PE

| Classe | Perfil do Usuário | Endpoint Requisitado | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CE1** | `Leitor`<br>`Bibliotecário`<br>`Administrador` | GET `/api/livros`<br>POST `/api/livros`<br>GET `/api/auditoria` | Válida | Sucesso no processamento; retornar HTTP 200 / 201 |
| **CE2** | `Leitor`<br>`Bibliotecário`<br>`Leitor` | POST `/api/livros`<br>GET `/api/auditoria`<br>DELETE `/api/livros/123` | Inválida | Rejeitar; retornar HTTP 403 Forbidden |

### Passos de Execução
1. Realizar a autenticação no sistema com uma conta pertencente a cada um dos perfis definidos (Leitor, Bibliotecário, Administrador) e obter o correspondente token JWT de cada um.
2. Disparar requisições HTTP para os endpoints indicados utilizando os respectivos tokens JWT correspondentes às classes de equivalência.
3. Validar se a API retorna HTTP 200/201 nos casos de **CE1** e bloqueia com HTTP 403 nos casos de **CE2**.