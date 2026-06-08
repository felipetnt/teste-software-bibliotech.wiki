# Relatório de Execução de Testes — Tipagem de Dados no Back-end (CT-046)

* **Ferramenta:** Postman Runner | Status Final: APROVADO
* **Métricas:** Total: 2 | Aprovados: 2 | Falhas: 0
* **Conclusão:** O back-end rejeitou com sucesso strings de texto em campos que esperavam valores numéricos diretamente via requisição de API (bypassando a interface), retornando erro 400 sem corromper o banco.