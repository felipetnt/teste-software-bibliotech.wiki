# Requisitos Funcionais (RF)

Esta seção documenta os Requisitos Funcionais do BiblioTech. Todos os Critérios de Aceitação (CA) estão descritos no formato **Gherkin (Dado / Quando / Então)** e focam em operações reais de interface e validações observáveis pelo usuário/testador, sem fazer menção a processos ou dados internos ocultos.

---

## RF1 – Cadastro de Livro

* **Classificação**: Funcional
* **Referência**: HdU1, HdU4, RdN1, RdN2, RdN4, RdN6
* **Descrição**: O sistema deve permitir que o Bibliotecário cadastre livros informando título, ano de publicação, autor(es) e editora.

### Critérios de Aceitação:

* **CA1.1 – Cadastro com editora existente**
  * **Dado** que o Bibliotecário está autenticado e na tela de cadastro de livro,
  * **Quando** preencher o título com "O Senhor dos Anéis", o ano de publicação com "1954", selecionar o autor cadastrado "J.R.R. Tolkien", selecionar a editora existente "HarperCollins" e clicar em "Confirmar Cadastro",
  * **Então** o sistema deve exibir a mensagem de sucesso "Livro cadastrado com sucesso!" e limpar os campos do formulário.

* **CA1.2 – Cadastro com inserção automática de nova editora**
  * **Dado** que o Bibliotecário está autenticado e na tela de cadastro de livro,
  * **Quando** preencher o título com "O Hobbit", o ano com "1937", selecionar o autor "J.R.R. Tolkien", digitar o nome de uma editora não cadastrada "Editora Nova Valida" no campo de busca/texto de editora e clicar em "Confirmar Cadastro",
  * **Então** o sistema deve cadastrar o livro com sucesso, exibir a mensagem "Livro cadastrado com sucesso!" e disponibilizar a "Editora Nova Valida" na lista de seleção para futuros cadastros.

* **CA1.3 – Validação de campo obrigatório ausente**
  * **Dado** que o Bibliotecário está na tela de cadastro de livro,
  * **Quando** preencher o ano com "1954", selecionar um autor e uma editora, mas deixar o campo de título vazio e clicar em "Confirmar Cadastro",
  * **Então** o sistema deve impedir o envio do formulário, manter os dados preenchidos e destacar o campo de título com a mensagem "O campo Título é obrigatório".

---

## RF2 – Cadastro de Autor

* **Classificação**: Funcional
* **Referência**: HdU2, RdN7
* **Descrição**: O sistema deve permitir cadastrar autores informando nome completo e nacionalidade.

### Critérios de Aceitação:

* **CA2.1 – Cadastro de autor com sucesso**
  * **Dado** que o Bibliotecário está na tela de cadastro de autor,
  * **Quando** preencher o nome com "J.K. Rowling", a nacionalidade com "Britânica" e clicar em "Confirmar Cadastro",
  * **Então** o sistema deve exibir a mensagem "Autor cadastrado com sucesso!" e limpar o formulário.

* **CA2.2 – Bloqueio de nome de autor em branco**
  * **Dado** que o Bibliotecário está na tela de cadastro de autor,
  * **Quando** preencher a nacionalidade com "Britânica", deixar o campo de nome vazio e clicar em "Confirmar Cadastro",
  * **Então** o sistema deve bloquear a submissão e exibir o alerta visual "O campo Nome é obrigatório".

---

## RF3 – Cadastro de Editora

* **Classificação**: Funcional
* **Referência**: HdU3, RdN3, RdN8
* **Descrição**: O sistema deve permitir cadastrar editoras informando o nome e o país sede.

### Critérios de Aceitação:

* **CA3.1 – Cadastro de editora com sucesso**
  * **Dado** que o Bibliotecário está na tela de cadastro de editora,
  * **Quando** preencher o nome com "Rocco", o país com "Brasil" e clicar em "Confirmar Cadastro",
  * **Então** o sistema deve exibir a mensagem "Editora cadastrada com sucesso!" e adicionar "Rocco" na lista de editoras.

* **CA3.2 – Bloqueio de nome de editora duplicado**
  * **Dado** que o Bibliotecário está na tela de cadastro de editora e a editora "Rocco" já existe no sistema,
  * **Quando** digitar "Rocco", preencher o país com "Brasil" e clicar em "Confirmar Cadastro",
  * **Então** o sistema deve impedir o cadastro e apresentar o alerta de erro "Já existe uma editora cadastrada com este nome".

---

## RF4 – Associar Autor a Livro

* **Classificação**: Funcional
* **Referência**: HdU5, RdN4, RdN5
* **Descrição**: O sistema deve permitir associar múltiplos autores a um livro durante o cadastro ou edição.

### Critérios de Aceitação:

* **CA4.1 – Associação de múltiplos autores com sucesso**
  * **Dado** que o Bibliotecário está editando o livro cadastrado "O Silmarillion",
  * **Quando** selecionar os autores "J.R.R. Tolkien" e "Christopher Tolkien" na lista de seleção e clicar em "Salvar Alterações",
  * **Então** o sistema deve fechar a edição, exibir a mensagem "Associação atualizada com sucesso!" e exibir ambos os nomes no painel de detalhes do livro.

---

## RF5 – Consultar Informações do Livro

* **Classificação**: Funcional
* **Referência**: HdU6, RdN10
* **Descrição**: O sistema deve permitir que qualquer usuário visualize as informações completas de um livro do acervo.

### Critérios de Aceitação:

* **CA5.1 – Visualização completa de detalhes do livro**
  * **Dado** que o usuário está na tela de pesquisa de livros do acervo,
  * **Quando** buscar por "1984" no campo de busca e clicar no botão "Visualizar Detalhes" no resultado correspondente,
  * **Então** o sistema deve direcionar o usuário para a página de detalhes, exibindo o título "1984", o autor "George Orwell" e a editora "Companhia das Letras".

---

## RF6 – Consultar Informações do Autor

* **Classificação**: Funcional
* **Referência**: HdU7, RdN5, RdN7
* **Descrição**: O sistema deve permitir consultar os dados biográficos de um autor e a lista de suas obras associadas.

### Critérios de Aceitação:

* **CA6.1 – Visualização de detalhes do autor**
  * **Dado** que o usuário está na tela de consulta de autores,
  * **Quando** buscar por "J.R.R. Tolkien" no campo de busca e clicar no nome do autor,
  * **Então** o sistema deve exibir a tela de perfil do autor mostrando a nacionalidade "Sul-africana", e a lista de suas obras no acervo contendo "O Hobbit" e "O Senhor dos Anéis".

---

## RF7 – Consultar Informações da Editora

* **Classificação**: Funcional
* **Referência**: HdU8, RdN3, RdN8
* **Descrição**: O sistema deve permitir consultar as informações de uma editora e a lista de livros publicados por ela.

### Critérios de Aceitação:

* **CA7.1 – Visualização de detalhes da editora**
  * **Dado** que o usuário está na tela de consulta de editoras,
  * **Quando** buscar por "HarperCollins" e clicar em "Visualizar Detalhes",
  * **Então** o sistema deve exibir a tela de perfil da editora contendo o país sede "Estados Unidos", e a listagem de livros publicados por ela contendo "O Senhor dos Anéis".

---

## RF8 – Edição e Exclusão de Registros (Integridade Referencial)

* **Classificação**: Funcional
* **Referência**: HdU9, RdN9
* **Descrição**: O sistema deve permitir a edição de registros de livros, autores e editoras, além de controlar a exclusão para garantir que dados vinculados não fiquem órfãos.

### Critérios de Aceitação:

* **CA8.1 – Exclusão de editora com vínculo impedida**
  * **Dado** que o Bibliotecário está na tela de gerenciamento de editoras e a editora "HarperCollins" possui livros associados,
  * **Quando** clicar no botão "Excluir" na linha da "HarperCollins" e confirmar na janela pop-up,
  * **Então** o sistema deve interromper a exclusão, manter a editora na lista e exibir o alerta de erro "Não é possível excluir esta editora pois há livros vinculados a ela".

* **CA8.2 – Exclusão de editora sem vínculos realizada com sucesso**
  * **Dado** que o Bibliotecário está na tela de gerenciamento de editoras e a "Editora Sem Livros" não possui nenhuma obra vinculada,
  * **Quando** clicar no botão "Excluir" e confirmar na janela pop-up,
  * **Então** o sistema deve remover a editora da tabela, atualizar a listagem na tela e exibir a mensagem "Editora removida com sucesso".

---

## RF9 – Autenticação e Segurança de Cadastro

* **Classificação**: Segurança / Funcional
* **Referência**: HdU10, RdN10, RdN11
* **Descrição**: O sistema deve autenticar usuários e aplicar regras de complexidade de senha no cadastro de novas contas.

### Critérios de Aceitação:

* **CA9.1 – Cadastro de usuário com senha fraca rejeitado**
  * **Dado** que o usuário está na tela de registro de nova conta,
  * **Quando** preencher o e-mail "teste@email.com", digitar a senha "12345" (menos de 8 caracteres e sem complexidade) e clicar em "Criar Conta",
  * **Então** o sistema deve impedir a criação da conta e exibir o alerta "A senha deve ter entre 8 e 128 caracteres e conter pelo menos uma letra maiúscula, uma minúscula, um número e um caractere especial".

* **CA9.2 – Login efetuado com sucesso**
  * **Dado** que o usuário possui conta ativa com o e-mail "admin@bibliotech.com" e senha "Admin@2026",
  * **Quando** preencher esses dados na tela de login e clicar em "Entrar",
  * **Então** o sistema deve autenticar o usuário, exibir a mensagem "Login realizado com sucesso! Bem-vindo(a)" e redirecioná-lo ao painel administrativo.
