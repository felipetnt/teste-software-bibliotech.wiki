# Modelagem de Teste Web — Análise de Valor de Borda (Bloqueio de Tentativas)

**Técnica:** Análise de Valor de Borda (AVB)  
**ID do Caso:** CT-016  
**Teste de referência:** TF03 — Bloqueio de conta por força bruta  
**Modo de falha controlado:** F03 — Bloqueio de conta não acionado após tentativas falhas  

### Fronteira de Tentativas Incorretas (Limite de 10 tentativas)
* **9ª Tentativa (Borda interna):** Login falha, mas a conta permanece ativa.
* **10ª Tentativa (Limite exato):** O sistema deve disparar o gatilho de segurança e bloquear a conta imediatamente.