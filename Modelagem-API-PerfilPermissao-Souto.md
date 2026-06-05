# Modelagem de Teste de API — Particionamento de Equivalência (Permissões)

**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso:** CT-011  
**Teste de referência:** TF33 — Listagem com permissão parcial  
**Modo de falha controlado:** F33 — Listagem exibe itens sem verificar permissão parcial  

### Pré-condições
* O usuário do teste possui o perfil de leitor restrito.

### Dados de Entrada (Partições de Equivalência)

| Classe | Campo / Perfil | Cenário de Entrada | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CE1** | perfil | Acesso a itens públicos | Válida | HTTP 200 OK — Retorna dados normais |
| **CE2** | perfil | Acesso a categorias restritas | Inválida | HTTP 403 Forbidden — Bloqueio no back-end |

### Passos de Execução
1. Efetuar o login com o perfil restrito.
2. Disparar uma requisição GET para o endpoint do acervo tentando acessar categorias restritas.