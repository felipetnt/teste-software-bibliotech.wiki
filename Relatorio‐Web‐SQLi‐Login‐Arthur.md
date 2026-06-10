# Relatório de Teste de Interface — SQL Injection Login

**Ferramenta:** Robot Framework + SeleniumLibrary

**Resultados**
* **CT02 (SQLi Payloads):** Aprovado.
* **Comportamento Obtido:** A tentativa de bypass foi bloqueada. A integração do Front-end com a API provou ser segura contra injeções booleanas básicas, exibindo a mensagem "Credenciais Inválidas" e não concedendo acesso ao painel.