# Modelagem de Teste de API — Particionamento de Equivalência (Unicidade)

**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso:** CT-002  
**Teste de referência:** TF05 — Unicidade de e-mail no cadastro  
**Modo de falha controlado:** F05 — E-mail duplicado aceito no cadastro  

### Partições de Equivalência

| Classe | Campo | Valor de Teste | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CE1** | email | `novo.pretao@email.com` | Inexistente | Sucesso; salvar no banco de dados (HTTP 201) |
| **CE2** | email | `ja_cadastrado@email.com` | Duplicado | Rejeitar; retornar HTTP 409 Conflict |