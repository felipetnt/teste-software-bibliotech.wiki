# Modelagem de Teste Web — Análise de Valor de Borda (Tamanho de Upload)

**Técnica:** Análise de Valor de Borda (AVB)  
**ID do Caso:** CT-020  
**Teste de referência:** TF23 — Upload de foto de perfil  
**Modo de falha controlado:** F23 — Upload sem limite de tamanho  

---

### 1. Tabela de Partições Contíguas

O tamanho do arquivo de imagem de perfil do usuário é validado no front-end para evitar consumo abusivo de armazenamento ([RdN15](file:///c:/Users/User/Desktop/teste-software-bibliotech.wiki/Regras-de-Neg%C3%B3cio-%28RdN%29.md)), resultando nas seguintes partições:

| Partição | Intervalo de Tamanho | Tipo de Dado | Primeiro Valor da Partição | Último Valor da Partição |
| :--- | :--- | :--- | :--- | :--- |
| **Partição 1** | [0.0, 5.0] MB | Válida | 0.0 MB (vazio/sem foto) | 5.0 MB |
| **Partição 2** | [5.1, $\infty$) MB | Inválida | 5.1 MB | n/a (indefinido) |

---

### 2. Tabela de Resultados para Valores Limites (Bordas)

Testando os valores nos arredores da fronteira de limite máximo (5.0 MB):

| Valor Limite (Borda) | Tamanho do Arquivo | Tipo de Entrada | Comportamento Esperado na Interface (Resultado) |
| :--- | :--- | :--- | :--- |
| **4.9 MB** (Borda Interna - P1) | 4.9 MB (`imagem_4_9mb.png`) | Válida | Permite upload sem restrições. A imagem é exibida no perfil do usuário. |
| **5.0 MB** (Limite Máximo - P1) | 5.0 MB (`imagem_5_0mb.png`) | Válida | Permite upload sem restrições. A imagem é exibida no perfil do usuário. |
| **5.1 MB** (Borda Externa - P2) | 5.1 MB (`imagem_5_1mb.png`) | Inválida | Intercepta e bloqueia o upload imediatamente. Exibe na tela o aviso: "O tamanho do arquivo excede o limite máximo permitido de 5.0 MB". |

---

### Passos de Execução
1. Acessar a tela de edição de perfil de usuário do BiblioTech.
2. Clicar no botão de alteração de imagem.
3. Tentar anexar sequencialmente os arquivos de teste de 4.9 MB, 5.0 MB e 5.1 MB.
4. Validar se a interface aceita e envia com sucesso os arquivos válidos e exibe a mensagem de restrição de 5.0 MB apenas na tentativa do arquivo de 5.1 MB.