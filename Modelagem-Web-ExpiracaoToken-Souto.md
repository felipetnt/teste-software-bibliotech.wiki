# Modelagem de Teste Web — Análise de Valor de Borda (Expiração de Token)

**Técnica:** Análise de Valor de Borda (AVB)  
**ID do Caso:** CT-026  
**Teste de referência:** TF22 — Rejeição de token expirado  
**Modo de falha controlado:** F22 — Token expirado não é rejeitado pela API e permite navegação  

---

### 1. Tabela de Partições Contíguas

O tempo de validade máximo de inatividade para um token JWT de sessão é fixado em 3600 segundos (1 hora), conforme a [RdN12](file:///c:/Users/User/Desktop/teste-software-bibliotech.wiki/Regras-de-Neg%C3%B3cio-%28RdN%29.md). A inatividade ($T$ em segundos) é dividida nas seguintes partições:

| Partição | Tempo de Inatividade ($T$) | Estado da Sessão | Primeiro Valor da Partição | Último Valor da Partição |
| :--- | :--- | :--- | :--- | :--- |
| **Partição 1** | [0, 3600] segundos | Sessão Ativa / Válida | 0 segundos | 3600 segundos |
| **Partição 2** | [3601, $\infty$) segundos | Sessão Expirada / Inválida | 3601 segundos | n/a (indefinido) |

---

### 2. Tabela de Resultados para Valores Limites (Bordas)

Analisando o comportamento do sistema de autenticação no segundo exato de transição do tempo limite de sessão:

| Valor Limite (Borda) | Tempo de Inatividade | Tipo de Entrada | Comportamento Esperado na Interface (Resultado) |
| :--- | :--- | :--- | :--- |
| **3599 s** (Borda Interna - P1) | 59 minutos e 59 segundos | Válida | O token permanece ativo. A requisição HTTP na API é processada e retorna HTTP 200 OK. O usuário navega normalmente. |
| **3600 s** (Limite Máximo - P1) | 60 minutos e 00 segundos | Válida | O token é aceito pela última vez no limite de tempo. Retorna HTTP 200 OK e renova o prazo de expiração se houver interação. |
| **3601 s** (Borda Externa - P2) | 60 minutos e 01 segundo | Inválida | A API intercepta a requisição com **HTTP 401 Unauthorized**. A interface redireciona o usuário para o `/login` com a mensagem: "Sua sessão expirou por inatividade". |

---

### Passos de Execução
1. Efetuar o login no BiblioTech e capturar o token de acesso.
2. Aguardar em inatividade total e forçar o envio de uma requisição de leitura do acervo exatamente nos limites de tempo da tabela (simulado alterando o tempo de expiração (`exp`) no payload do token para fins de laboratório).
3. Confirmar se o redirecionamento visual imediato para `/login` ocorre exatamente no segundo posterior ao limite máximo (3601 segundos).