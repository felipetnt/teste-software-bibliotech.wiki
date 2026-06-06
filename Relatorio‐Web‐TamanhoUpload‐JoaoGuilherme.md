# Relatório de Execução de Testes Web — Filtro de Tamanho de Upload (CT-007)

Este relatório documenta a validação automatizada de interface (End-to-End) para o cenário de restrição de tamanho de upload de arquivos no ecossistema do BiblioTech, utilizando o Robot Framework e a SeleniumLibrary.

### 📋 Detalhes do Caso de Teste
* **ID do Cenário:** CT-007 (Filtro de Upload de Imagem de Perfil)
* **Objetivo:** Garantir que o sistema barra na interface arquivos maiores que o limite estipulado (5.0 MB) e aceita arquivos na borda permitida (4.9 MB).
* **Ferramentas Utilizadas:** Robot Framework, SeleniumLibrary e VS Code.

---

### 💻 Script de Teste Executado (.robot)

```robotframework
*** Settings ***
Documentation     Suíte de testes para validação de upload de arquivos de perfil.
Library           SeleniumLibrary

*** Variables ***
${URL}            [https://felipetnt.github.io/teste-software-bibliotech/](https://felipetnt.github.io/teste-software-bibliotech/)  # URL do Mock/Interface
${BROWSER}        chrome
${INPUT_FILE}     id=upload-avatar
${MENSAGEM_ERRO}  xpath=//div[@class='error-message']

*** Test Cases ***
CT-007.1 - Validar Bloqueio de Arquivo Acima do Limite (5.1 MB)
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Choose File     ${INPUT_FILE}    ${EXECDIR}/tests/fixtures/imagem_5_1MB.jpg
    Wait Until Element Is Visible    ${MENSAGEM_ERRO}    timeout=5s
    Element Text Should Be    ${MENSAGEM_ERRO}    Extensão ou tamanho de arquivo não permitido.
    [Teardown]    Close Browser

CT-007.2 - Validar Sucesso de Arquivo Dentro do Limite (4.9 MB)
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Choose File     ${INPUT_FILE}    ${EXECDIR}/tests/fixtures/imagem_4_9MB.jpg
    Page Should Not Contain Element    ${MENSAGEM_ERRO}
    [Teardown]    Close Browser 
==============================================================================
Cadastro Perfil :: Suíte de testes para validação de upload de arquivos...
==============================================================================
CT-007.1 - Validar Bloqueio de Arquivo Acima do Limite (5.1 MB)       | PASS |
------------------------------------------------------------------------------
CT-007.2 - Validar Sucesso de Arquivo Dentro do Limite (4.9 MB)       | PASS |
------------------------------------------------------------------------------
Cadastro Perfil :: Suíte de testes para validação de upload...        | PASS |
2 tests, 2 passed, 0 failed
==============================================================================
Output:  C:\projeto\bibliotech\tests\robot\output.xml
Report:  C:\projeto\bibliotech\tests\robot\report.html
Log:     C:\projeto\bibliotech\tests\robot\log.html