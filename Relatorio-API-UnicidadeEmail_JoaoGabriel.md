# Relatório de Execução de Testes — Unicidade de E-mail (CT-002)

* **Ferramenta:** Postman Runner | Data: 02/06/2026
* **Status:** **Aprovado**

### Resumo Técnico
O teste de concorrência disparado provou que tentativas de cadastro duplo retornam o status HTTP 409 Conflict de maneira consistente, protegendo o banco contra duplicidade de escopo.

### Resultado:

{
    "message": "E-mail já cadastrado",
    "codigo": "EMAIL_DUPLICADO"
}