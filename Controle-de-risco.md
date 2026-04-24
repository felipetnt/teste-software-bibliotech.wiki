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
## TF06 — Submissão de formulário com campos obrigatórios vazios

**Descrição do teste:**  
Tentar submeter o formulário de cadastro com cada campo obrigatório vazio individualmente e com todos os campos vazios simultaneamente. O sistema deve rejeitar a submissão e indicar claramente quais campos são obrigatórios, sem persistir nenhum registro.

**Referência ao modo de falha:** F06 — Campos obrigatórios aceitos em branco

---

## TF07 — Upload de arquivo malicioso

**Descrição do teste:**  
Tentar fazer upload de arquivos com extensão e MIME type inválidos (ex: arquivo `.exe` renomeado para `.jpg`, arquivo `.php`, arquivo com MIME type `application/x-executable`). O sistema deve rejeitar todos os arquivos fora da whitelist permitida (jpg, png, gif) e registrar a tentativa para fins de auditoria.

**Referência ao modo de falha:** F07 — Upload de foto sem validação de tipo de arquivo

---

## TF08 — Performance de listagem com grande volume de dados

**Descrição do teste:**  
Popular o banco de dados com 10.000 registros e verificar que a listagem com paginação responde em até 2 segundos para a primeira página. Aumentar para 50.000 registros e verificar que o tempo de resposta permanece abaixo de 5 segundos. O teste valida que a query utiliza LIMIT/OFFSET corretamente.

**Referência ao modo de falha:** F08 — Resultados não paginados com grande volume

---

## TF09 — Isolamento de dados entre usuários

**Descrição do teste:**  
Criar dois usuários distintos (Usuário A e Usuário B), cada um com seus próprios registros. Autenticar como Usuário A e verificar que nenhum registro do Usuário B aparece nos resultados de listagem, busca ou relatório. Repetir com Usuário B. O teste valida o escopo de tenant na query.

**Referência ao modo de falha:** F09 — Filtro de busca retorna dados de outro usuário

---

## TF10 — Ordenação numérica correta

**Descrição do teste:**  
Inserir registros com valores numéricos variados (ex: 1, 2, 10, 20, 100, 200) e verificar que a ordenação ascendente retorna: 1, 2, 10, 20, 100, 200. Uma ordenação lexicográfica incorreta retornaria: 1, 10, 100, 2, 20, 200. O teste valida o tipo de dados utilizado na cláusula ORDER BY.

**Referência ao modo de falha:** F10 — Ordenação por coluna numérica usa ordenação lexicográfica

---
## TF11 — Consistência do relatório após atualização de dados

*Descrição do teste:*  
Gerar um relatório, alterar dados relevantes e gerar o relatório novamente imediatamente após. O segundo relatório deve refletir os dados atualizados. Se houver cache, o TTL deve ser inferior a 60 segundos para dados operacionais. O teste valida a política de invalidação de cache.

*Referência ao modo de falha:* F11 — Relatório gerado com dados desatualizados (cache obsoleto)

---

## TF12 — Exportação de PDF com caracteres especiais

*Descrição do teste:*  
Gerar relatórios PDF com nomes e conteúdos que incluam caracteres acentuados (ç, ã, â, ê, ô, á, é, í, ó, ú), símbolos comuns (/, -, &, @) e caracteres de moeda (R$, €). O arquivo gerado deve ser legível sem caracteres corrompidos ou substituídos por símbolos inválidos.

*Referência ao modo de falha:* F12 — Exportação PDF falha em caracteres especiais

---

## TF13 — Fuso horário correto em relatórios

*Descrição do teste:*  
Configurar o perfil do usuário com timezone America/Sao_Paulo (UTC-3) e gerar um relatório com dados cujas datas estão armazenadas em UTC. Verificar que as datas exibidas no relatório estão convertidas corretamente para UTC-3. Repetir o teste com usuário configurado em Europe/Lisbon (UTC+1).

*Referência ao modo de falha:* F13 — Relatório de datas exibe fuso horário incorreto

---

## TF14 — Envio de e-mail de confirmação no cadastro

*Descrição do teste:*  
Realizar o cadastro completo de um novo usuário e verificar, em até 60 segundos, que o e-mail de confirmação foi recebido no endereço informado. O e-mail deve conter link de verificação válido. O teste deve ser executado no ambiente de staging com SMTP real ou serviço de e-mail de teste (ex: Mailtrap).

*Referência ao modo de falha:* F14 — E-mail de confirmação não enviado após cadastro

---

## TF15 — Notificação push com conteúdo vazio

*Descrição do teste:*  
Disparar notificações push a partir de templates com campos de título e/ou corpo vazios ou nulos. O sistema deve rejeitar o envio de notificações com conteúdo vazio antes do disparo, registrando o erro internamente, e nunca entregar uma notificação vazia ao dispositivo do usuário.

*Referência ao modo de falha:* F15 — Notificação push entregue sem conteúdo

---


## TF16 — SQL injection no formulário de login

*Descrição do teste:*  
Inserir payloads clássicos de SQL injection nos campos de e-mail e senha (ex: ' OR '1'='1, admin'--, '; DROP TABLE users;--). O sistema deve rejeitar as requisições sem executar nenhum comando SQL não autorizado. O teste valida o uso de prepared statements ou ORM com binding de parâmetros.

*Referência ao modo de falha:* F16 — Campos de login vulneráveis a SQL injection

---

## TF17 — XSS no campo de busca

*Descrição do teste:*  
Inserir payloads XSS no campo de busca (ex: <script>alert('xss')</script>, "><img src=x onerror=alert(1)>). O sistema deve sanitizar a entrada e não executar nenhum script no navegador. O teste valida o escape de saída HTML e a política de Content Security Policy (CSP).

*Referência ao modo de falha:* F17 — Campo de busca vulnerável a XSS

---

## TF18 — Rate limiting de API

*Descrição do teste:*  
Enviar 100 requisições por minuto para um endpoint sensível (ex: login, cadastro) e verificar que o sistema retorna HTTP 429 (Too Many Requests) após atingir o limite configurado. Verificar que o header Retry-After é retornado e que requisições legítimas são liberadas após o período de cooldown.

*Referência ao modo de falha:* F18 — API sem rate limiting

---

## TF19 — Relatório com dados nulos no período

*Descrição do teste:*  
Gerar um relatório para um período em que não há dados ou em que alguns campos do registro estão com valor nulo. O sistema deve exibir o relatório normalmente, tratando valores nulos como zero, traço ou "N/A" conforme especificado. Nenhuma exceção ou stack trace deve ser exibido ao usuário.

*Referência ao modo de falha:* F19 — Relatório exportado com dados corrompidos

---

## TF20 — Controle de acesso a dados por permissão

*Descrição do teste:*  
Autenticar como usuário com perfil de permissão restrita (ex: perfil "visualizador") e tentar acessar via API dados pertencentes a outros usuários ou fora do escopo de sua permissão. Todas as requisições devem retornar HTTP 403 (Forbidden). O teste deve cobrir acesso direto por ID e listagem filtrada.

*Referência ao modo de falha:* F20 — Usuário acessa dados fora de sua permissão

---

## TF21 — Reenvio de e-mail de confirmação

*Descrição do teste:*  
Acessar a funcionalidade de reenvio de e-mail de confirmação para uma conta não verificada e verificar que o e-mail é enviado corretamente. Tentar o reenvio múltiplas vezes rapidamente e verificar que há rate limiting aplicado. Tentar reenvio para conta já verificada e verificar que o sistema retorna erro adequado.

*Referência ao modo de falha:* F21 — Reenvio de e-mail de confirmação não funciona

---

## TF22 — Rejeição de token expirado

*Descrição do teste:*  
Emitir um token JWT com tempo de expiração curto (ex: 5 segundos para fins de teste), aguardar a expiração e realizar uma requisição autenticada. O sistema deve retornar HTTP 401 com mensagem indicando que o token expirou. O cliente deve ser direcionado a renovar o token via refresh token ou reautenticação.

*Referência ao modo de falha:* F22 — Token expirado não é rejeitado pela API

---

## TF23 — Limite de tamanho de arquivo no upload

*Descrição do teste:*  
Tentar fazer upload de arquivos com tamanhos variados: 4,9 MB (abaixo do limite), 5 MB (exatamente no limite) e 5,1 MB (acima do limite). O sistema deve aceitar os dois primeiros e rejeitar o terceiro com mensagem clara de erro. O teste valida os valores de borda do limite configurado.

*Referência ao modo de falha:* F23 — Upload sem limite de tamanho

---

## TF24 — Busca com caracteres especiais

*Descrição do teste:*  
Inserir termos de busca contendo caracteres especiais (ex: %, _, *, ?, [, ], \) e verificar que o sistema retorna resultados corretos sem erros 500. Testar também com strings vazias e com apenas espaços. O sistema deve sanitizar e escapar corretamente os parâmetros antes de montar a query.

*Referência ao modo de falha:* F24 — Busca com caracteres especiais retorna erro 500

---

## TF25 — Controle de sessões concorrentes

*Descrição do teste:*  
Realizar login com o mesmo usuário em dois navegadores diferentes simultaneamente. Verificar o comportamento esperado conforme especificado: bloquear a sessão anterior, manter ambas ou exigir confirmação. O sistema deve manter estado consistente e não permitir comportamentos inesperados por concorrência.

*Referência ao modo de falha:* F25 — Múltiplas sessões simultâneas sem controle
## TF26 — Overflow em campo numérico

*Descrição do teste:*  
Inserir valores numéricos extremos nos campos do formulário (ex: 99999999999999, -99999999999999, 2147483648 para overflow de inteiro 32-bit) e verificar que o sistema rejeita ou trata adequadamente os valores fora do intervalo permitido, sem erros de banco de dados ou comportamento inesperado.

*Referência ao modo de falha:* F26 — Campo numérico aceita valor muito grande (overflow)

---

## TF27 — Acesso a relatório de outro usuário

*Descrição do teste:*  
Autenticar como Usuário A, obter o ID de um relatório pertencente ao Usuário B e tentar acessá-lo diretamente via URL (ex: /relatorios/123). O sistema deve retornar HTTP 403 ou 404, sem expor o conteúdo do relatório. O teste valida a verificação de propriedade do recurso (IDOR prevention).

*Referência ao modo de falha:* F27 — Usuário acessa relatório de outro usuário pela URL

---

## TF28 — Envio de e-mail com template inválido

*Descrição do teste:*  
Disparar o envio de e-mail com um template corrompido, ausente ou com variáveis de substituição indefinidas (ex: {{nome_usuario}} sem valor correspondente). O sistema deve rejeitar o envio antes de disparar o e-mail, registrar o erro internamente e não entregar mensagem ilegível ao usuário.

*Referência ao modo de falha:* F28 — E-mail enviado com template inválido ou corrompido

---

## TF29 — Proteção CSRF em formulários

*Descrição do teste:*  
Simular uma requisição cross-site forjada para endpoints sensíveis (ex: alteração de senha, exclusão de conta) sem incluir o token CSRF. O sistema deve rejeitar a requisição com HTTP 403. Verificar que o token CSRF é único por sessão e não reutilizável após uso.

*Referência ao modo de falha:* F29 — Formulários sem proteção CSRF

---

## TF30 — Validação de formato de data

*Descrição do teste:*  
Inserir datas em formatos inválidos (ex: 32/13/2024, 2024-13-32, ontem, 00/00/0000) e datas com formato válido mas semanticamente inválidas (ex: 31 de fevereiro). O sistema deve rejeitar todas as entradas inválidas com mensagem de erro adequada, sem persistir o registro.

*Referência ao modo de falha:* F30 — Campo de data aceita formato inválido


## TF31 — Acesso indevido a relatório por ID na URL

*Descrição do teste:*  
Enumerar IDs de relatório (ex: /relatorios/1, /relatorios/2, ...) com usuário autenticado sem permissão sobre esses recursos. O sistema deve retornar HTTP 403 ou 404 para todos os IDs que não pertencem ao usuário autenticado. O teste valida a implementação de controle de acesso em nível de objeto.

*Referência ao modo de falha:* F31 — Relatório de outro usuário acessível via ID na URL

---

## TF32 — Notificação push duplicada

*Descrição do teste:*  
Disparar o mesmo evento de notificação múltiplas vezes em rápida sucessão (ex: duplo clique em botão, requisições paralelas) e verificar que apenas uma notificação push é entregue ao usuário. O teste valida a implementação de idempotência no serviço de notificações (ex: chave de idempotência ou deduplicação).

*Referência ao modo de falha:* F32 — Push duplicado enviado múltiplas vezes

---

## TF33 — Listagem com permissão parcial

*Descrição do teste:*  
Configurar um usuário com permissão de leitura apenas para um subconjunto de categorias de itens. Verificar que a listagem exibe apenas os itens para os quais o usuário tem permissão, sem misturar itens restritos. O filtro de permissão deve ser aplicado no back-end, não apenas no front-end.

*Referência ao modo de falha:* F33 — Listagem exibe itens sem verificar permissão parcial

---

## TF34 — Campo numérico com entrada de texto

*Descrição do teste:*  
Inserir strings de texto em campos que esperam valores numéricos (ex: "abc", "doze", "12.34.56") via API diretamente (ignorando validação do front-end). O back-end deve rejeitar a requisição com HTTP 400 e mensagem clara de erro de tipo, sem persistir o valor inválido no banco de dados.

*Referência ao modo de falha:* F34 — Campo numérico aceita string sem erro

---

## TF35 — Relatório com campos nulos

*Descrição do teste:*  
Inserir registros com campos opcionais nulos e gerar um relatório que inclua esses registros. O sistema deve renderizar o relatório sem lançar exceções, substituindo valores nulos por representação adequada ("—", "0" ou "N/A" conforme especificado). Nenhum stack trace deve ser visível ao usuário.

*Referência ao modo de falha:* F35 — Relatório gerado com campos nulos exibe exceção

