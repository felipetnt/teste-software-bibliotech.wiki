# Modelagem de Teste Web — Análise de Valor de Borda (Comprimento da Senha)

**Técnica:** Análise de Valor de Borda (AVB)  
**ID do Caso:** CT-015  
**Teste de referência:** TF01 — Validação de complexidade de senha  

### Fronteiras de Caracteres da Senha (Mínimo de 8 caracteres)

| Borda | Comprimento do Valor | Tipo | Comportamento Esperado |
| :--- | :--- | :--- | :--- |
| **Borda Externa** | 7 caracteres (`Ab1!345`) | Inválida | Bloquear ação; exibir erro em tempo real |
| **Limite Mínimo** | 8 caracteres (`Ab1!3456`) | Válida | Permitir submissão do formulário |