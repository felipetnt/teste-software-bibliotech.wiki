# Modelagem de Teste de API — Particionamento de Equivalência (Formato de Data)

**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso:** CT-012  
**Teste de referência:** TF30 — Validação de formato de data  
**Modo de falha controlado:** F30 — Campo de data aceita formato inválido  

### Descrição Detalhada das Partições de Equivalência (PE)

O campo de data de nascimento (`dataNascimento`) de usuários ou autores no BiblioTech é validado em nível de formato de máscara e de consistência semântica de calendário. O domínio de dados é dividido em:

1. **CE1 — Formato e Semântica de Data Válidos (Classe Válida)**:
   * **Regra**: Datas formatadas no padrão ISO-8601 (`AAAA-MM-DD`) que correspondam a dias reais existentes no calendário.
   * **Valores de Teste Recomendados**: `2000-05-10`, `1990-12-31`, `2024-02-29` (ano bissexto válido).
   * **Comportamento Esperado**: API aceita a data, realiza a criação do registro e retorna HTTP 201 Created.

2. **CE2 — Formato de Máscara Inválido (Classe Inválida)**:
   * **Regra**: Strings que representam datas, mas que não utilizam a máscara `AAAA-MM-DD` com hífens separadores.
   * **Valores de Teste Recomendados**: `10/05/2000` (padrão brasileiro), `2000.05.10` (uso de pontos), `10-05-2000` (inversão dia/mês/ano).
   * **Comportamento Esperado**: API rejeita o dado com erro de formato de entrada e retorna HTTP 400 Bad Request.

3. **CE3 — Semântica de Calendário Inválida (Classe Inválida)**:
   * **Regra**: Strings estruturadas na máscara `AAAA-MM-DD`, mas cujos valores de dia, mês ou ano não existem na realidade cronológica (ex: dia inexistente, mês maior que 12, ou fevereiro inexistente em ano não bissexto).
   * **Valores de Teste Recomendados**: `2000-02-30` (30 de fevereiro), `2023-02-29` (29 de fevereiro em ano não bissexto), `2000-04-31` (31 de abril - abril possui apenas 30 dias), `2000-13-05` (mês 13 inexistente).
   * **Comportamento Esperado**: API detecta a inconsistência temporal, recusa o dado e retorna HTTP 400 Bad Request.

---

### Tabela de Execução de Testes PE

| Classe | Descrição | Valores de Teste | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CE1** | ISO-8601 e Data Real do Calendário | `2000-05-10`, `2024-02-29` | Válida | Sucesso no processamento (HTTP 201) |
| **CE2** | Máscara de formatação incorreta | `10/05/2000`, `2000.05.10` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |
| **CE3** | Data inexistente no calendário | `2000-02-30`, `2023-02-29`, `2000-13-05` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |

### Passos de Execução
1. Enviar uma requisição POST para o endpoint do cadastro contendo o payload estruturado com o campo `dataNascimento`.
2. Alternar os valores de teste no campo `dataNascimento` cobrindo todas as três classes de equivalência descritas.
3. Analisar se o status de resposta HTTP (201 para CE1, 400 para CE2 e CE3) e a mensagem de retorno estão corretos.