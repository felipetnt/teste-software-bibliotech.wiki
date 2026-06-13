# Plano de Qualidade

## 1. Introdução

O Plano de Qualidade do sistema **BiblioTech** tem como objetivo definir critérios objetivos e métricas formais para avaliar a qualidade do software durante todo o seu ciclo de desenvolvimento e homologação.

O sistema foi criado para auxiliar no gerenciamento de uma livraria, permitindo o cadastro e consulta de livros, autores e editoras, além da associação entre essas entidades.

Este plano baseia-se nas diretrizes de qualidade da norma **ISO/IEC 25010**, focando em garantir que o software funcione corretamente de acordo com os requisitos estabelecidos, de maneira confiável, ágil e facilmente mantível.

---

## 2. Atributos de Qualidade Selecionados e Metas SMART

Para o escopo do BiblioTech, selecionamos os 5 atributos da ISO 25010 que possuem maior impacto no sucesso do produto e na operação das rotinas de teste. A seguir, detalha-se a justificativa, as metas quantitativas (SMART) e os procedimentos para aferição de cada atributo:

---

## 2.1 Adequação Funcional (Funcionalidade)

### Justificativa
Garantir que o sistema forneça funções que atendam às necessidades declaradas e implícitas do gerenciamento do acervo, executando corretamente o cadastro e a relação de livros, autores e editoras.

### Metas (SMART)
* **Meta F1**: Alcançar **100% de cobertura** das funcionalidades críticas especificadas nos Requisitos Funcionais (RF1 a RF9) cobertas por testes válidos.
* **Meta F2**: Obter uma **taxa de aprovação de casos de teste de 100%** para os fluxos principais (caminho feliz) e de no mínimo **95%** para fluxos alternativos e de exceção na etapa de homologação, com **zero defeitos** de severidade crítica ("blocker") sem resolução.

### Ferramentas e Procedimentos
* Execução e registro sistemático de casos de teste de caixa-preta baseados nos critérios de aceitação em Gherkin.
* Aferição automatizada de execução de testes de API e testes de integração utilizando JUnit, registrando o percentual de sucesso na build de CI/CD.

---

## 2.2 Usabilidade (Operabilidade e Acessibilidade)

### Justificativa
A interface do BiblioTech deve permitir que Bibliotecários e Leitores naveguem e realizem suas ações de forma intuitiva, reduzindo o tempo de operação e a incidência de erros operacionais.

### Metas (SMART)
* **Meta U1**: O tempo médio gasto por um operador para cadastrar um livro (inserindo título, ano, selecionando um autor e uma editora existentes) deve ser de no máximo **45 segundos**, medido a partir de testes com um grupo mínimo de 5 usuários.
* **Meta U2**: Atingir uma **taxa de sucesso de 100% na conclusão das tarefas de busca e consulta de detalhes** (livros, autores e editoras) por usuários comuns sem necessidade de suporte, manual externo ou instruções adicionais.
* **Meta U3**: Garantir que todos os elementos visuais de texto e controle obedeçam à taxa de contraste mínimo de **4.5:1** para texto normal e **3:1** para texto grande, em conformidade com o padrão de acessibilidade WCAG 2.1 (Nível AA).

### Ferramentas e Procedimentos
* Testes de observação de tempo de tarefa cronometrados com usuários representativos.
* Avaliação de contraste de cores e validações de usabilidade usando ferramentas de inspeção de acessibilidade (como Google Lighthouse Acessibilidade ou extensões de contraste de HSL/RGB).

---

## 2.3 Confiabilidade (Tolerância a Falhas e Maturidade)

### Justificativa
O sistema deve proteger a integridade dos dados cadastrados e aplicar as regras de negócio de maneira estrita, impedindo corrupção do banco de dados ou inconsistências de associação.

### Metas (SMART)
* **Meta C1**: Garantir **100% de integridade referencial** no banco de dados. Nenhuma deleção de editora ou autor associada a livro ativo deve ser processada, devendo exibir erro controlado na tela em **100%** das tentativas.
* **Meta C2**: Manter a **taxa de falhas inesperadas na API (erros HTTP 500) em menos de 0.5%** sobre o total de requisições de testes disparados nos ciclos de integração contínua.

### Ferramentas e Procedimentos
* Testes de integração automatizados simulando exclusão concorrente de chaves estrangeiras e verificação de integridade no banco.
* Coleta de logs de execução e monitoramento de retornos HTTP nas ferramentas de automação de testes.

---

## 2.4 Eficiência de Desempenho (Comportamento Temporal)

### Justificativa
As consultas no acervo e o processamento de cadastros devem ocorrer de forma fluida, sem latência que prejudique a experiência do usuário, mesmo sob demandas concorrentes moderadas.

### Metas (SMART)
* **Meta D1**: O tempo médio de resposta para requisições de consulta na API (métodos GET) deve ser **inferior a 200 ms** para até 20 usuários realizando consultas simultâneas.
* **Meta D2**: O tempo para que a página web renderize o conteúdo principal legível (Largest Contentful Paint - LCP) deve ser de no máximo **1.5 segundos** sob conexões de banda larga padrão.

### Ferramentas e Procedimentos
* Testes de desempenho utilizando K6 ou Apache JMeter configurados para disparar requisições em paralelo.
* Auditoria automatizada de performance web via Google Lighthouse executado localmente ou em ambiente de testes.

---

## 2.5 Manutenibilidade (Modificabilidade e Analisabilidade)

### Justificativa
A base de código do BiblioTech deve ser limpa, autoexplicativa e extensível, permitindo que a equipe de engenharia identifique bugs e adicione novos recursos rapidamente.

### Metas (SMART)
* **Meta M1**: Garantir uma **cobertura de testes unitários mínima de 80%** das classes do back-end.
* **Meta M2**: Manter a **complexidade ciclomática média inferior a 10** por método do sistema.
* **Meta M3**: A taxa de **duplicação de código** deve ser mantida em no máximo **5%** de linhas duplicadas em todo o repositório.

### Ferramentas e Procedimentos
* Integração de ferramentas de cobertura de testes (como JaCoCo para Java ou Jest Coverage para JS) na pipeline.
* Utilização de analisadores estáticos de código (como SonarQube, ESLint, PMD) executados na esteira Git para bloquear códigos que violem os limites de complexidade ou duplicação.

---

## 3. Metodologia de Validação da Qualidade

A validação da qualidade será executada de forma sistemática nas seguintes etapas de desenvolvimento:

1. **Testes Unitários e Estáticos**: Executados a cada commit para verificar as metas de complexidade (M2) e duplicação (M3).
2. **Pipeline de Integração Contínua**: Execução automática dos testes de API para validar a taxa de erro HTTP 500 (C2) e cobertura funcional (F1 e F2).
3. **Bateria de Testes Manuais**: Executada antes da liberação para verificar os critérios Gherkin da interface (F1) e a usabilidade visual (U2 e U3).
4. **Testes de Desempenho Finais**: Executados periodicamente para auditar o tempo de resposta sob concorrência (D1) e o tempo de carregamento da interface (D2).

Qualquer desvio das metas estipuladas gerará uma notificação de bug prioritário na fila de correção antes do encerramento da Sprint correspondente.

---

## 4. Métodos de Qualidade Utilizados na Indústria

Para garantir a aplicação destas metas no fluxo de engenharia moderno, o projeto recomenda o emprego das seguintes tecnologias corporativas:

### Pipeline de Integração Contínua (CI)
A execução automatizada de testes a cada alteração previne regressões.
* **GitHub Actions** ou **GitLab CI**: Para automação de linting, testes unitários (JUnit) e geração automática de relatórios de cobertura.

### Análise Estática de Código
Ferramentas dedicadas a verificar a manutenibilidade e a segurança estática da base de código.
* **SonarQube**: Avalia ativamente a cobertura, duplicação, complexidade e possíveis vulnerabilidades de segurança de maneira visual.

### Testes de Carga e Estresse
Utilização de ferramentas de simulação em ambientes profissionais para testar a escalabilidade do sistema.
* **k6** ou **JMeter**: Excelentes para criar scripts de tráfego de usuários reais acessando o endpoint do BiblioTech de forma concorrente e medindo a latência sob estresse.