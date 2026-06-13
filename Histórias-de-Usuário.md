# Perfis de Usuário (Personas) e Histórias de Usuário (HdU)

## 1. Perfis de Usuário (Personas)

Para contextualizar as necessidades de negócio do sistema BiblioTech, definimos três perfis de usuários com diferentes níveis de permissão e responsabilidades:

1. **Administrador do Sistema (Admin)**: 
   * **Perfil**: Profissional de TI ou gestor do sistema.
   * **Responsabilidades**: Configurar parâmetros do sistema (regras de expiração de token, rate limits, limites de tamanho de upload) e acompanhar logs ou relatórios de auditoria de segurança.
   * **Acesso**: Acesso total a todas as áreas administrativas, relatórios de auditoria e configurações do sistema.

2. **Bibliotecário / Operador**: 
   * **Perfil**: Funcionário da biblioteca encarregado da curadoria física e digital.
   * **Responsabilidades**: Cadastrar novos livros, autores e editoras; manter as associações atualizadas; realizar a edição e exclusão de itens obsoletos ou incorretos do acervo.
   * **Acesso**: Permissão completa de escrita (cadastro, edição, exclusão e consulta) no acervo, mas sem acesso às configurações de infraestrutura e logs administrativos de segurança.

3. **Leitor / Usuário Comum**: 
   * **Perfil**: Estudantes, pesquisadores e frequentadores da biblioteca.
   * **Responsabilidades**: Consultar o acervo, pesquisar livros, visualizar detalhes de autores e editoras parceiras.
   * **Acesso**: Acesso exclusivo de leitura (consulta) no acervo. Não possui permissão para cadastrar, editar ou excluir dados.

---

## 2. Histórias de Usuário (HdU)

Abaixo estão descritas as histórias de usuário mapeadas para atender aos objetivos específicos e de segurança do projeto BiblioTech:

* **HdU1 (Cadastro de Livros)**:  
  Como **Bibliotecário**, quero cadastrar livros no sistema para que o acervo físico esteja devidamente digitalizado e disponível para busca.

* **HdU2 (Cadastro de Autores)**:  
  Como **Bibliotecário**, quero cadastrar autores no sistema para manter o registro biográfico dos escritores associados à biblioteca.

* **HdU3 (Cadastro de Editoras)**:  
  Como **Bibliotecário**, quero cadastrar editoras no sistema para catalogar as publicadoras das obras do acervo.

* **HdU4 (Associação de Editoras)**:  
  Como **Bibliotecário**, quero associar um livro a uma única editora parceira para registrar corretamente quem publicou aquela edição específica.

* **HdU5 (Associação de Autores)**:  
  Como **Bibliotecário**, quero associar um ou mais autores a um livro para indicar de forma correta e detalhada a autoria das obras.

* **HdU6 (Consulta de Livros)**:  
  Como **Leitor**, quero consultar as informações completas de um livro (título, autores e editora) para saber se a edição atende à minha pesquisa acadêmica.

* **HdU7 (Consulta de Autores)**:  
  Como **Leitor**, quero consultar as informações de um autor cadastrado para visualizar seus dados de nacionalidade e a lista de livros dele que pertencem ao acervo.

* **HdU8 (Consulta de Editoras)**:  
  Como **Leitor**, quero consultar as informações de uma editora cadastrada para visualizar seu país sede e todos os livros publicados por ela no acervo.

* **HdU9 (Manutenção de Dados)**:  
  Como **Bibliotecário**, quero editar ou excluir registros de livros, autores e editoras para corrigir falhas de digitação e limpar dados obsoletos, desde que respeitadas as regras de integridade do acervo.

* **HdU10 (Autenticação e Segurança)**:  
  Como **Usuário Autenticado** (Admin ou Bibliotecário), quero efetuar login utilizando e-mail e senha segura para garantir que minhas credenciais estejam protegidas contra acessos não autorizados.