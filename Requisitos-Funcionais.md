 # RF1 – Cadastro de livro

Classificação: Funcional

Referência: HdU1, RdN1, RdN2

Descrição:
O sistema deve permitir cadastrar livros informando título, autores relacionados e editora.

## Critério de aceitação (Gherkin):

 Dado que o administrador esteja na tela de cadastro de livro,
quando informar os dados do livro e digitar a editora e confirmar o cadastro,
então o sistema deve registrar o livro no acervo. Caso a editora já exista, ela é mantida; caso não exista, a editora é cadastrada.

# RF2 – Cadastro de autor

Classificação: Funcional

Referência: HdU2

Descrição:
O sistema deve permitir cadastrar autores no sistema.

## Critério de aceitação:

Dado que o administrador esteja na tela de cadastro de autor,
quando informar os dados do autor e confirmar o cadastro,
então o sistema deve registrar o autor no sistema.

# RF3 – Cadastro de editora

Classificação: Funcional

Referência: HdU3, RdN3

Descrição:
O sistema deve permitir cadastrar editoras responsáveis pela publicação dos livros.

## Critério de aceitação:

Dado que o administrador esteja na tela de cadastro de editora,
quando informar os dados da editora e confirmar o cadastro,
então o sistema deve registrar a editora no sistema.

# RF4 – Associar autor a livro

Classificação: Funcional

Referência: HdU4, RdN4, RdN5

Descrição:
O sistema deve permitir associar um ou mais autores a um livro.

## Critério de aceitação:

Dado que existam autores e livros cadastrados,
quando o administrador selecionar um livro e associar um ou mais autores,
então o sistema deve registrar a relação entre autores e o livro.

# RF5 – Consultar informações do livro

Classificação: Funcional

Referência: HdU5

Descrição:
O sistema deve permitir visualizar as informações completas de um livro.

## Critério de aceitação:

Dado que existam livros cadastrados,
quando o usuário consultar um livro,
então o sistema deve exibir o título, os autores e a editora.



