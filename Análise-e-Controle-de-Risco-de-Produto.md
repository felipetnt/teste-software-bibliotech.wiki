# Análise e Controle de Risco de Produto

## Tabela FMEA

> **Escala:** Severidade (S), Ocorrência (O) e Detecção (D) variam de 1 a 10.  
> **RPN** = S × O × D. Quanto maior o RPN, maior a prioridade de ação.

| ID  | Função do produto       | Modo de falha                                              | Efeito da falha                                      | Causa potencial                                    | S  | O  | D  | RPN | Ações propostas                                             |
|-----|-------------------------|------------------------------------------------------------|------------------------------------------------------|----------------------------------------------------|----|----|----|-----|-------------------------------------------------------------|
| F01 | Autenticação de usuário | Senha aceita sem validação de complexidade                 | Conta comprometida por senha fraca                   | Regra de negócio não implementada                  | 8  | 5  | 4  | 160 | Implementar validação de força de senha (TF01)              |
| F02 | Autenticação de usuário | Sessão não expira após inatividade                         | Acesso indevido por terceiro                         | Timeout de sessão não configurado                  | 7  | 4  | 3  | 84  | Teste de expiração de sessão após 30 min (TF02)             |
| F03 | Autenticação de usuário | Bloqueio de conta não acionado após tentativas falhas      | Ataque de força bruta bem-sucedido                   | Contador de tentativas não implementado            | 9  | 3  | 5  | 135 | Teste de brute force: 10 tentativas geram bloqueio (TF03)   |
| F04 | Autenticação de usuário | Token JWT aceito após logout                               | Risco de acesso indevido após encerramento de sessão | Lista negra de tokens não mantida                  | 8  | 4  | 6  | 192 | Teste de token invalidado após logout (TF04)                |
| F05 | Cadastro de usuário     | E-mail duplicado aceito no cadastro                        | Dois usuários com mesmo e-mail; confusão de identidade | Validação de unicidade ausente no banco           | 6  | 5  | 3  | 90  | Teste de unicidade de e-mail no cadastro (TF05)             |