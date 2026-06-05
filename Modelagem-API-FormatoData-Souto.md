# Modelagem de Teste de API — Particionamento de Equivalência (Formato de Data)

**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso:** CT-012  
**Teste de referência:** TF30 — Validação de formato de data  
**Modo de falha controlado:** F30 — Campo de data aceita formato inválido  

### Partições de Equivalência Mapeadas

| Classe | Campo | Valor de Teste | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CE1** | dataNascimento | `2000-05-10` | ISO Válido | Sucesso na API (HTTP 201) |
| **CE2** | dataNascimento | `31 de fevereiro` | Semântica Inválida | Rejeitar; retornar HTTP 400 Bad Request |