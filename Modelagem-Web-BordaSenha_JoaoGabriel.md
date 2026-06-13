# Modelagem de Teste Web — Análise de Valor de Borda (Comprimento da Senha)

**Técnica:** Análise de Valor de Borda (AVB)  
**ID do Caso:** CT-015  
**Teste de referência:** TF01 — Validação de complexidade de senha  
**Modo de falha controlado:** F01 — Aceitação de senha fora dos limites de caracteres  

---

### 1. Tabela de Partições Contíguas

O comprimento de caracteres aceitos para a senha do usuário possui limites estabelecidos pelas regras de negócio ([RdN10](file:///c:/Users/User/Desktop/teste-software-bibliotech.wiki/Regras-de-Neg%C3%B3cio-%28RdN%29.md)), resultando nas seguintes partições contíguas:

| Partição | Intervalo de Comprimento | Tipo | Primeiro Valor da Partição | Último Valor da Partição |
| :--- | :--- | :--- | :--- | :--- |
| **Partição 1** | [0, 7] caracteres | Inválida | 0 caracteres | 7 caracteres |
| **Partição 2** | [8, 128] caracteres | Válida | 8 caracteres | 128 caracteres |
| **Partição 3** | [129, $\infty$) caracteres | Inválida | 129 caracteres | n/a (indefinido) |

---

### 2. Tabela de Resultados para Valores Limites (Bordas)

Analisando as fronteiras de transição entre as partições (pontos de transição em 8 e 128 caracteres), realizam-se as medições nos seguintes valores limites:

| Valor Limite (Borda) | Comprimento do Valor | Tipo de Entrada | Comportamento Esperado na Interface (Resultado) |
| :--- | :--- | :--- | :--- |
| **7** (Borda Externa - P1) | 7 caracteres (`Ab1!345`) | Inválida | Rejeitar submissão; exibir aviso em tempo real "A senha deve ter no mínimo 8 caracteres". |
| **8** (Limite Mínimo - P2) | 8 caracteres (`Ab1!3456`) | Válida | Aceitar campo; permitir submissão do formulário. |
| **9** (Borda Interna - P2) | 9 caracteres (`Ab1!34567`) | Válida | Aceitar campo; permitir submissão do formulário. |
| **127** (Borda Interna - P2) | 127 caracteres | Válida | Aceitar campo; permitir submissão do formulário. |
| **128** (Limite Máximo - P2) | 128 caracteres | Válida | Aceitar campo; permitir submissão do formulário. |
| **129** (Borda Externa - P3) | 129 caracteres | Inválida | Rejeitar entrada de caracteres ou exibir aviso visual "A senha deve ter no máximo 128 caracteres". |

---

### Passos de Execução
1. Acessar a tela de cadastro de nova conta do BiblioTech.
2. No campo "Senha", preencher sequencialmente valores correspondentes a cada comprimento da tabela acima.
3. Verificar a resposta da interface para cada caso e confirmar se os bloqueios visuais ou alertas de erro são acionados apenas nas bordas inválidas.