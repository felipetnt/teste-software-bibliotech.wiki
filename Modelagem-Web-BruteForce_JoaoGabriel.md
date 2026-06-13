# Modelagem de Teste Web — Análise de Valor de Borda (Bloqueio de Tentativas)

**Técnica:** Análise de Valor de Borda (AVB)  
**ID do Caso:** CT-016  
**Teste de referência:** TF03 — Bloqueio de conta por força bruta  
**Modo de falha controlado:** F03 — Bloqueio de conta não acionado após tentativas falhas  

---

### 1. Tabela de Partições Contíguas

O número de tentativas consecutivas de login incorretas permitidas antes do bloqueio temporário é regido pela [RdN13](file:///c:/Users/User/Desktop/teste-software-bibliotech.wiki/Regras-de-Neg%C3%B3cio-%28RdN%29.md), resultando nas seguintes partições contíguas:

| Partição | Intervalo de Tentativas Falhas | Estado da Conta | Primeiro Valor da Partição | Último Valor da Partição |
| :--- | :--- | :--- | :--- | :--- |
| **Partição 1** | [1, 9] tentativas falhas | Ativa (Acesso Permitido) | 1 tentativa | 9 tentativas |
| **Partição 2** | [10, $\infty$) tentativas falhas | Bloqueada Temporariamente | 10 tentativas | n/a (indefinido) |

---

### 2. Tabela de Resultados para Valores Limites (Bordas)

Analisando o comportamento do sistema nos limites do gatilho de segurança (ponto de transição na 10ª tentativa falha):

| Valor Limite (Borda) | Tentativas Efetuadas | Tipo de Estado | Comportamento Esperado na Interface (Resultado) |
| :--- | :--- | :--- | :--- |
| **9** (Borda Interna - P1) | 9 tentativas consecutivas incorretas | Válida (Sem Bloqueio) | O login falha. A conta permanece ativa. Exibe o aviso: "Senha incorreta. Você possui mais 1 tentativa antes do bloqueio". |
| **10** (Limite Exato - P2) | 10 tentativas consecutivas incorretas | Inválida (Bloqueada) | O login falha. O sistema bloqueia a conta temporariamente e exibe o alerta: "Esta conta foi bloqueada devido ao excesso de tentativas falhas. Tente novamente mais tarde". |
| **11** (Borda Externa - P2) | 11 tentativas consecutivas incorretas | Inválida (Bloqueada) | O sistema recusa a submissão imediatamente sem validar a credencial no banco de dados, retornando o aviso de conta bloqueada. |

---

### Passos de Execução
1. Acessar a tela de login do BiblioTech com o e-mail de um usuário existente.
2. Inserir senhas incorretas consecutivamente.
3. Verificar a resposta e o estado da conta na 9ª, 10ª e 11ª tentativas consecutivas, confirmando o bloqueio visual imediato no limite estipulado.