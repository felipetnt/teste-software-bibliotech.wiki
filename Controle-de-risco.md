# Controle de Risco

> Esta página descreve as **ações de controle baseadas em teste** definidas a partir da análise FMEA.  
> Cada ação inclui a descrição do teste e a referência ao modo de falha controlado.

---

## TF01 — Validação de complexidade de senha

**Descrição do teste:**  
Verificar que o sistema rejeita senhas que não atendam ao critério mínimo de complexidade: pelo menos 8 caracteres, uma letra maiúscula, um número e um caractere especial. O teste deve cobrir entradas válidas e inválidas conforme partições de equivalência definidas no caso CT-001.

**Referência ao modo de falha:** F01 — Senha aceita sem validação de complexidade

---

## TF02 — Expiração de sessão por inatividade

**Descrição do teste:**  
Simular inatividade do usuário por 30 minutos e verificar que a sessão é encerrada automaticamente. Após o encerramento, qualquer requisição autenticada deve retornar HTTP 401. O teste deve validar os valores de borda: 29min59s (sessão ativa) e 30min00s (sessão expirada).

**Referência ao modo de falha:** F02 — Sessão não expira após inatividade

---

## TF03 — Bloqueio de conta por força bruta

**Descrição do teste:**  
Realizar 10 tentativas consecutivas de login com senha incorreta para um mesmo usuário e verificar que a conta é bloqueada na décima tentativa. Verificar que o sistema exibe mensagem adequada e que a conta permanece bloqueada até desbloqueio manual ou por tempo definido.

**Referência ao modo de falha:** F03 — Bloqueio de conta não acionado após tentativas falhas

---

## TF04 — Invalidação de token após logout

**Descrição do teste:**  
Realizar login, capturar o token JWT emitido, efetuar logout e, em seguida, realizar uma requisição autenticada com o token capturado. O sistema deve retornar HTTP 401 ou 403, indicando que o token foi invalidado. O teste valida que a lista negra de tokens está sendo consultada corretamente.

**Referência ao modo de falha:** F04 — Token JWT aceito após logout

---

## TF05 — Unicidade de e-mail no cadastro

**Descrição do teste:**  
Cadastrar um usuário com um e-mail válido e, em seguida, tentar cadastrar outro usuário com o mesmo e-mail. O sistema deve retornar erro HTTP 409 (Conflict) ou equivalente, com mensagem clara ao usuário. O teste também verifica que o banco de dados não persiste o registro duplicado.

**Referência ao modo de falha:** F05 — E-mail duplicado aceito no cadastro

---
