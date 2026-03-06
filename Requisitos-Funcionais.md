 # RF1 – Cadastro de livro

Classificação: Funcional

Referência: HdU1, RdN1, RdN2

Descrição:
O sistema deve permitir cadastrar livros informando título, autores relacionados e editora.

## Critério de aceitação (Gherkin):

 Dado que o administrador esteja na tela de cadastro de livro
 Quando informar os dados do livro e digitar a editora
 E confirmar o cadastro
 Então o sistema deve registrar o livro no acervo, caso a editora já exista a editora é mantida, caso não exista a editora é cadastrada.

# RF2 – Cadastro de autor

Classificação: Funcional

Referência: HdU2

Descrição:
O sistema deve permitir cadastrar autores no sistema.

## Critério de aceitação:

Dado que o administrador esteja na tela de cadastro de autor
Quando informar os dados do autor
E confirmar o cadastro
Então o sistema deve registrar o autor no sistema

# RF3 – Cadastro de editora

Classificação: Funcional

Referência: HdU3, RdN3

Descrição:
O sistema deve permitir cadastrar editoras responsáveis pela publicação dos livros.

## Critério de aceitação:

Dado que o administrador esteja na tela de cadastro de editora
Quando informar os dados da editora
E confirmar o cadastro
Então o sistema deve registrar a editora no sistema

# RF4 – Associar autor a livro

Classificação: Funcional

Referência: HdU4, RdN4, RdN5

Descrição:
O sistema deve permitir associar um ou mais autores a um livro.

## Critério de aceitação:

Dado que existam autores e livros cadastrados
Quando o administrador selecionar um livro
E associar um ou mais autores
Então o sistema deve registrar a relação entre autores e livro

# RF5 – Consultar informações do livro

Classificação: Funcional

Referência: HdU5

Descrição:
O sistema deve permitir visualizar as informações completas de um livro.

## Critério de aceitação:

Dado que existam livros cadastrados
Quando o usuário consultar um livro
Então o sistema deve exibir título, autores e editora



