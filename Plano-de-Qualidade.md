# Plano de Qualidade

## 1. Introdução

O Plano de Qualidade do sistema **BiblioTech** tem como objetivo definir critérios para avaliar a qualidade do software durante o desenvolvimento.

O sistema foi criado para auxiliar no gerenciamento de uma livraria, permitindo o cadastro e consulta de livros, autores e editoras, além da associação entre essas entidades.

Este plano é baseado no modelo de qualidade da **ISO/IEC 25010**, que define características importantes para garantir que um software funcione corretamente, seja confiável e fácil de utilizar.

---

## 2. Atributos de Qualidade Selecionados

Nem todos os atributos da ISO 25010 são necessários para este projeto. Por isso, foram selecionados os que são mais relevantes para o sistema BiblioTech.

Os atributos escolhidos foram:

- Funcionalidade  
- Usabilidade  
- Confiabilidade  
- Desempenho  
- Manutenibilidade  

Esses atributos foram escolhidos porque estão diretamente relacionados com o objetivo do sistema, que é permitir o cadastro e a consulta correta de informações sobre livros, autores e editoras.

---

## 2.1 Funcionalidade

### Justificativa

A funcionalidade é essencial para garantir que o sistema execute corretamente as operações principais do projeto.

Entre essas operações estão:

- Cadastro de livros  
- Cadastro de autores  
- Cadastro de editoras  
- Associação de autores aos livros  
- Consulta das informações de livros cadastrados  

Se essas funcionalidades não estiverem funcionando corretamente, o sistema não cumpre seu objetivo principal.

### Metas

- Todos os requisitos funcionais devem ser implementados.  
- Pelo menos **90% dos testes funcionais** devem ser executados com sucesso.

### Ferramentas e Procedimentos

- Testes manuais baseados nos critérios de aceitação dos requisitos.  
- Testes automatizados utilizando **JUnit**.

---

## 2.2 Usabilidade

### Justificativa

O sistema deve ser simples de utilizar, permitindo que os usuários realizem cadastros e consultas de forma rápida e sem dificuldades.

Uma boa usabilidade facilita o uso do sistema e reduz a chance de erros durante o cadastro de informações.

### Metas

- Usuários devem conseguir cadastrar um livro sem dificuldades.  
- O tempo médio para realizar um cadastro deve ser **menor que 1 minuto**.

### Ferramentas e Procedimentos

- Testes com usuários.  
- Observação do uso do sistema durante a execução das tarefas.

---

## 2.3 Confiabilidade

### Justificativa

A confiabilidade garante que os dados cadastrados no sistema estejam corretos e que as regras de negócio sejam respeitadas.

Alguns exemplos dessas regras são:

- Cada livro deve possuir um identificador único.  
- Um livro deve estar associado a apenas uma editora.  
- Um livro pode possuir vários autores.

### Metas

- Evitar inconsistências nos dados cadastrados.  
- Garantir que as regras de negócio sejam sempre respeitadas.

### Ferramentas e Procedimentos

- Testes de integração.  
- Validação das regras de negócio durante os testes.

---

## 2.4 Desempenho

### Justificativa

O sistema deve responder rapidamente às operações realizadas pelos usuários, principalmente durante cadastros e consultas.

Mesmo com o aumento da quantidade de livros cadastrados, o sistema deve continuar apresentando um desempenho adequado.

### Metas

- Consultas devem retornar resultados rapidamente.  
- O cadastro de informações deve ocorrer sem atrasos perceptíveis.

### Ferramentas e Procedimentos

- Testes simples de desempenho.  
- Medição do tempo de resposta do sistema durante as operações.

---

## 2.5 Manutenibilidade

### Justificativa

A manutenibilidade está relacionada à facilidade de modificar ou corrigir o sistema no futuro.

Um código bem organizado facilita a correção de erros e a implementação de novas funcionalidades.

### Metas

- Código organizado e bem estruturado.  
- Utilização de boas práticas de programação.  
- Comentários nas partes mais importantes do código.

### Ferramentas e Procedimentos

- Revisão de código.  
- Utilização de controle de versão com **Git**.

---

## 3. Metodologia de Validação da Qualidade

A qualidade do sistema será avaliada por meio da execução de testes durante a fase de desenvolvimento.

O processo seguirá as seguintes etapas:

1. Criação de casos de teste baseados nos requisitos funcionais.  
2. Execução dos testes no sistema.  
3. Registro dos resultados obtidos.  
4. Verificação se as metas de qualidade foram atingidas.

Caso algum teste apresente falha, o erro deverá ser corrigido e o teste executado novamente para garantir que o problema foi resolvido.

---

## 4. Métodos de Qualidade Utilizados na Indústria

Alguns métodos de avaliação de qualidade são comuns em ambientes profissionais, mas podem não ser totalmente aplicados neste projeto devido a limitações de tempo e recursos.

### Testes Automatizados em Pipeline

Em projetos profissionais, é comum utilizar **integração contínua** para executar testes automaticamente sempre que o código é atualizado.

Ferramentas que poderiam ser utilizadas:

- GitHub Actions  
- Jenkins  

### Testes de Carga

Em sistemas maiores, também são realizados testes simulando muitos usuários utilizando o sistema ao mesmo tempo para verificar se o desempenho continua adequado.

Ferramentas que poderiam ser utilizadas:

- JMeter  
- Gatling  

---

## 5. Conclusão

Este plano de qualidade define critérios para avaliar o funcionamento e a qualidade do sistema **BiblioTech**, utilizando como base o modelo **ISO/IEC 25010**.

Através da definição de testes, metas e métodos de validação, será possível verificar se o sistema atende aos requisitos estabelecidos e garantir que ele funcione corretamente para o gerenciamento do acervo literário.