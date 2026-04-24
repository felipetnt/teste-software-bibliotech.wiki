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
| F06 | Cadastro de usuário     | Campos obrigatórios aceitos em branco                      | Registro incompleto compromete funcionalidades       | Validação client-side ignorável                    | 5  | 6  | 4  | 120 | Teste de submissão com campos vazios (TF06)                 |
| F07 | Cadastro de usuário     | Upload de foto sem validação de tipo de arquivo            | Injeção de arquivos maliciosos                       | Falta de whitelist de MIME types                   | 9  | 3  | 5  | 135 | Teste de upload de arquivo .exe disfarçado de imagem (TF07) |
| F08 | Listagem de dados       | Resultados não paginados com grande volume                 | Timeout ou travamento da interface                   | Ausência de paginação na query                     | 6  | 7  | 4  | 168 | Teste de performance com 10.000 registros (TF08)            |
| F09 | Listagem de dados       | Filtro de busca retorna dados de outro usuário             | Exposição de dados privados                          | Falta de escopo de tenant na query                 | 10 | 2  | 6  | 120 | Teste de isolamento de dados entre usuários (TF09)          |
| F10 | Listagem de dados       | Ordenação por coluna numérica usa ordenação lexicográfica  | Resultados em ordem incorreta                        | Tipo de dado inconsistente entre front e back      | 4  | 6  | 3  | 72  | Teste de ordenação com valores numéricos variados (TF10)    |
| F11 | Emissão de relatório    | Relatório gerado com dados desatualizados (cache obsoleto) | Decisão baseada em dados incorretos                  | TTL de cache muito longo                           | 7  | 5  | 5  | 175 | Teste de consistência de relatório após alteração (TF11)    |
| F12 | Emissão de relatório    | Exportação PDF falha em caracteres especiais               | Arquivo corrompido ou ilegível                       | Encoding UTF-8 não tratado na biblioteca PDF       | 5  | 4  | 3  | 60  | Teste de exportação com nomes contendo ç, ã, ê (TF12)      |
| F13 | Emissão de relatório    | Relatório de datas exibe fuso horário incorreto            | Discrepância de horário para usuários internacionais | Conversão de timezone não aplicada                 | 6  | 5  | 4  | 120 | Teste de relatório com usuário em UTC-3 e UTC+1 (TF13)      |
| F14 | Notificações            | E-mail de confirmação não enviado após cadastro            | Usuário não verifica conta; redução de conversão     | Serviço SMTP não configurado para produção         | 6  | 4  | 5  | 120 | Teste de envio de e-mail no fluxo de cadastro (TF14)        |
| F15 | Notificações            | Notificação push entregue sem conteúdo                     | Experiência degradada; notificação inútil            | Payload vazio em edge case de template             | 4  | 3  | 4  | 48  | Teste de notificação com template de mensagem vazio (TF15)  |
| F16 | Autenticação de usuário | Campos de login vulneráveis a SQL injection                | Bypass de autenticação; exposição do banco de dados  | Ausência de prepared statements                    | 10 | 2  | 4  | 80  | Teste de SQL injection no campo de login (TF16)             |
| F17 | Listagem de dados       | Campo de busca vulnerável a XSS                            | Execução de scripts maliciosos no navegador          | Ausência de sanitização de input                   | 8  | 3  | 4  | 96  | Teste de XSS no campo de busca (TF17)                       |
| F18 | Autenticação de usuário | API sem rate limiting                                      | Sobrecarga do servidor por requisições automatizadas | Ausência de controle de taxa de requisições        | 7  | 5  | 4  | 140 | Teste de rate limiting de API (TF18)                        |
| F19 | Emissão de relatório    | Relatório exportado com dados corrompidos                  | Informação errada entregue ao usuário final          | Erro na serialização de dados nulos                | 7  | 3  | 5  | 105 | Teste de relatório com dados nulos no período (TF19)        |
| F20 | Listagem de dados       | Usuário acessa dados fora de sua permissão                 | Violação de controle de acesso                       | Ausência de verificação de autorização na API      | 10 | 2  | 5  | 100 | Teste de permissão de acesso a dados (TF20)                 |             |
| F21 | Notificações            | Reenvio de e-mail de confirmação não funciona              | Usuário bloqueado sem verificação de conta           | Endpoint de reenvio sem tratamento de erro         | 5  | 4  | 4  | 80  | Teste de reenvio de e-mail de confirmação (TF21)            |
| F22 | Autenticação de usuário | Token expirado não é rejeitado pela API                    | Usuário com sessão expirada mantém acesso            | Validação de expiração de token ausente            | 8  | 3  | 3  | 72  | Teste de token expirado rejeitado (TF22)                    |
| F23 | Cadastro de usuário     | Upload sem limite de tamanho                               | Esgotamento de disco ou DoS                          | Ausência de validação de tamanho de arquivo        | 8  | 4  | 4  | 128 | Teste de limite de tamanho de upload (TF23)                 |
| F24 | Listagem de dados       | Busca com caracteres especiais retorna erro 500            | Falha não tratada exposta ao usuário                 | Ausência de sanitização de parâmetros de busca     | 6  | 4  | 3  | 72  | Teste de busca com caracteres especiais (TF24)              |
| F25 | Autenticação de usuário | Múltiplas sessões simultâneas sem controle                 | Inconsistência de estado; risco de segurança         | Ausência de gestão de sessões concorrentes         | 6  | 5  | 5  | 150 | Teste de sessão concorrente (TF25)                          |
| F26 | Cadastro de usuário     | Campo numérico aceita valor muito grande (overflow)        | Comportamento inesperado ou crash                    | Ausência de validação de intervalo                 | 5  | 4  | 3  | 60  | Teste de overflow em campo numérico (TF26)                  |
| F27 | Emissão de relatório    | Usuário acessa relatório de outro usuário pela URL         | Exposição de dados confidenciais                     | Ausência de verificação de propriedade do recurso  | 10 | 2  | 5  | 100 | Teste de relatório sem permissão (TF27)                     |
| F28 | Notificações            | E-mail enviado com template inválido ou corrompido         | Comunicação ininteligível com o usuário              | Ausência de validação de template antes do envio   | 5  | 3  | 4  | 60  | Teste de e-mail com template inválido (TF28)                |
| F29 | Autenticação de usuário | Formulários sem proteção CSRF                              | Ação maliciosa executada em nome do usuário          | Ausência de token CSRF nos formulários             | 9  | 2  | 5  | 90  | Teste de CSRF em formulários (TF29)                         |
| F30 | Cadastro de usuário     | Campo de data aceita formato inválido                      | Erro de parsing ou registro corrompido               | Ausência de validação de formato de data           | 5  | 5  | 3  | 75  | Teste de validação de formato de data (TF30)                |
| F31 | Emissão de relatório    | Relatório de outro usuário acessível via ID na URL         | Quebra de isolamento entre contas                    | IDOR (Insecure Direct Object Reference)            | 10 | 2  | 5  | 100 | Teste de acesso a relatório de outro usuário (TF31)         |
| F32 | Notificações            | Push duplicado enviado múltiplas vezes                     | Spam ao usuário; degradação da experiência           | Ausência de idempotência no disparo de push        | 4  | 4  | 4  | 64  | Teste de push duplicado (TF32)                              |
| F33 | Listagem de dados       | Listagem exibe itens sem verificar permissão parcial       | Usuário vê itens restritos mesclados à listagem      | Filtro de permissão não aplicado no back-end       | 8  | 3  | 5  | 120 | Teste de listagem com permissão parcial (TF33)              |
| F34 | Cadastro de usuário     | Campo numérico aceita string sem erro                      | Dado inválido persistido no banco                    | Ausência de validação de tipo no back-end          | 5  | 5  | 3  | 75  | Teste de campo numérico com string (TF34)                   |
| F35 | Emissão de relatório    | Relatório gerado com campos nulos exibe exceção            | Erro exposto ao usuário; relatório não é gerado      | Ausência de tratamento de valores nulos na query   | 6  | 4  | 4  | 96  | Teste de relatório com dados nulos (TF35)                   |

---

## Matriz FMEA — Severidade × Ocorrência

> Os modos de falha são posicionados conforme seus valores de **Severidade** (eixo Y) e **Ocorrência** (eixo X).  
> A cor de fundo indica a zona de risco.

|               | **Ocorrência baixa (1–3)** | **Ocorrência média (4–6)** | **Ocorrência alta (7–10)** |
|---------------|:--------------------------:|:--------------------------:|:--------------------------:|
| **Severidade alta (7–10)**   | **MEDIUM** F03, F07, F16, F18, F22, F29 | **HIGH** F01, F04, F23, F25 | **HIGH** F08 |
| **Severidade média (4–6)**   | **LOW** F12, F15, F26, F28, F32 | **MEDIUM** F05, F06, F13, F14, F19, F24, F30, F34 | **HIGH** — |
| **Severidade crítica (9–10)** | **MEDIUM** F09, F20, F27, F31 | **HIGH** — | **HIGH** — |

**Legenda:**
- LOW **Risco baixo** — RPN ≤ 80: monitorar
- MEDIUM **Risco médio** — RPN 81–150: planejar ação corretiva
- HIGH **Risco alto** — RPN > 150: ação imediata necessária

> **Atenção especial:** F01 (RPN 160), F04 (RPN 192), F08 (RPN 168), F11 (RPN 175) e F18 (RPN 140) apresentam os maiores RPNs e devem ser priorizados.

