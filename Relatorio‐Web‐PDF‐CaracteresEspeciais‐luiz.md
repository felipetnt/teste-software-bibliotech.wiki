# Relatório de Execução de Testes Web — UTF-8 PDF Validation

**Contexto do Sistema:** Biblioteca Tech (Exportação de Comprovantes e Relatórios)  
**ID do Caso Base:** CT-019  
**Tipo de Teste:** Automatizado (Interface / E2E)

---

## 1. Resumo da Execução

* **Ferramenta Utilizada:** Robot Framework + SeleniumLibrary
* **Status Final:** 🟢 **PASS** (Aprovado)

---

## 2. Objetivo do Teste
Garantir que a aplicação web consiga exportar arquivos PDF (ex: comprovantes de devolução, relatórios de acervo) contendo caracteres especiais, acentuações e padrões UTF-8 (como "ç", "ã", "é") provenientes do banco de dados, sem corromper o texto ou desformatar a estrutura visual do documento.

## 3. Conclusão e Resultados Obtidos
A suíte de testes automatizados executou o fluxo completo de geração de PDF com sucesso. O robô validou o arquivo final gerado e atestou o comportamento esperado do sistema:

* **Critério de Aceite Atingido:** O robô comprovou que os caracteres complexos e acentuados foram corretamente repassados do front-end e empacotados pela biblioteca geradora de PDF. 
* **Evidência de Sucesso:** Não ocorreu nenhuma quebra estrutural no layout do documento e não houve o aparecimento de interrogações (`?`) ou glifos corrompidos (mojibake) no lugar das letras acentuadas.