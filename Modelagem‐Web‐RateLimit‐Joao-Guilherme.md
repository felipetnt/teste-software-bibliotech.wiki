# Modelagem de Teste Web — Análise de Valor de Borda (Rate Limit)

**Técnica:** Análise de Valor de Borda (AVB)  
**ID do Caso:** CT-024  
**Teste de referência:** TF18 — Controle de taxa de requisição por IP  
**Modo de falha controlado:** F18 — API sem rate limiting  

---

### 1. Tabela de Partições Contíguas

O número máximo de requisições aceitas pela API do BiblioTech por endereço IP em um intervalo de 60 segundos é estabelecido na [RdN14](file:///c:/Users/User/Desktop/teste-software-bibliotech.wiki/Regras-de-Neg%C3%B3cio-%28RdN%29.md), resultando nas seguintes partições:

| Partição | Intervalo de Requisições por Minuto | Tipo | Primeiro Valor da Partição | Último Valor da Partição |
| :--- | :--- | :--- | :--- | :--- |
| **Partição 1** | [1, 100] requisições | Válida | 1 requisição | 100 requisições |
| **Partição 2** | [101, $\infty$) requisições | Inválida | 101 requisições | n/a (indefinido) |

---

### 2. Tabela de Resultados para Valores Limites (Bordas)

Analisando o comportamento do gateway da API na transição da 100ª para a 101ª requisição dentro do mesmo minuto:

| Valor Limite (Borda) | Volume de Requisições no Minuto | Tipo de Entrada | Comportamento Esperado da API (Resultado) |
| :--- | :--- | :--- | :--- |
| **99** (Borda Interna - P1) | 99 requisições | Válida | A requisição de número 99 é processada e retorna dados normais (ex: HTTP 200 OK). |
| **100** (Limite Máximo - P1) | 100 requisições | Válida | A requisição de número 100 é processada e retorna dados normais (ex: HTTP 200 OK). |
| **101** (Borda Externa - P2) | 101 requisições | Inválida | A requisição de número 101 é interceptada e bloqueada, retornando **HTTP 429 Too Many Requests**. A interface exibe aviso de limite excedido. |

---

### Passos de Execução
1. Configurar um script de automação (ex: Postman ou K6) para disparar requisições em alta velocidade contra o endpoint público de listagem de livros `/api/livros`.
2. Contabilizar a taxa de requisições.
3. Verificar a resposta para as requisições de número 99, 100 e 101. Confirmar se a de número 101 recebe o retorno de erro HTTP 429 e se o IP é temporariamente bloqueado.