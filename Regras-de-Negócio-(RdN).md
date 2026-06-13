# Regras de Negócio (RdN)

O sistema BiblioTech é regido pelas seguintes regras de negócio, as quais devem ser estritamente seguidas pelas regras de sistema e validadas nos cenários de teste:

## 1. Cadastro e Relacionamento do Acervo

* **RdN1**: Cada livro cadastrado deve possuir um identificador único e obrigatório no sistema (ISBN ou ID sequencial autogerado).
* **RdN2**: Um livro deve estar associado a exatamente uma editora previamente cadastrada.
* **RdN3**: Uma editora pode estar associada a múltiplos livros ou a nenhum (caso seja um cadastro recente de editora).
* **RdN4**: Um livro deve estar associado a pelo menos um autor cadastrado, podendo possuir múltiplos autores.
* **RdN5**: Um autor pode participar da autoria de múltiplos livros ou de nenhum (caso seja um cadastro recente de autor).
* **RdN6**: O cadastro de um livro exige obrigatoriamente: Título (não vazio, máximo de 255 caracteres), Ano de Publicação (valor numérico positivo, menor ou igual ao ano atual), pelo menos um Autor e uma Editora.
* **RdN7**: O cadastro de um autor exige obrigatoriamente: Nome Completo (não vazio, contendo apenas letras e espaços, máximo de 150 caracteres) e Nacionalidade.
* **RdN8**: O cadastro de uma editora exige obrigatoriamente: Nome da Editora (único e não vazio, máximo de 100 caracteres) e País Sede.
* **RdN9**: Para garantir a integridade referencial dos dados do acervo, não é permitida a exclusão de um autor ou de uma editora que possua livros associados no sistema. A exclusão só será concluída se todos os livros vinculados forem previamente excluídos ou reassociados a outros registros.

## 2. Segurança, Autenticação e Infraestrutura

* **RdN10 (Complexidade de Senha)**: No cadastro ou alteração de dados, a senha do usuário deve possuir comprimento mínimo de 8 caracteres e máximo de 128 caracteres, contendo obrigatoriamente pelo menos 1 letra maiúscula, 1 letra minúscula, 1 dígito numérico e 1 caractere especial (ex: `@`, `#`, `$`, `!`, `%`, `*`, `?`, `&`).
* **RdN11 (Unicidade e Formato de E-mail)**: O e-mail de cadastro de usuário deve ser único em todo o sistema e seguir o padrão de formato de e-mail válido (conforme especificação RFC 5322, por exemplo: `usuario@dominio.com`).
* **RdN12 (Expiração de Token JWT)**: Por razões de segurança, o token de autenticação JWT de um usuário logado expira após 3600 segundos (1 hora) de inatividade, exigindo que o usuário realize um novo login.
* **RdN13 (Bloqueio de Conta por Força Bruta)**: Como medida preventiva contra ataques de força bruta, a conta de um usuário será bloqueada temporariamente para novas tentativas de login após 10 tentativas consecutivas de login com senha incorreta.
* **RdN14 (Rate Limit da API)**: O gateway ou servidor de API deve limitar o número de requisições de um mesmo endereço IP a no máximo 100 requisições por minuto. Requisições excedentes devem ser bloqueadas imediatamente.
* **RdN15 (Tamanho e Tipo de Upload)**: O upload de fotos de perfil de usuários é restrito ao tamanho máximo de 5.0 MB e deve aceitar apenas arquivos com extensões de imagem válidas (PNG, JPG ou JPEG).
* **RdN16 (Intervalo de Datas para Relatórios)**: A geração de relatórios de auditoria exige a especificação de um período em que a Data Inicial deve ser menor ou igual à Data Final informada (intervalo mínimo de 0 dias).