# Monitoramento - Rastreabilidade

> Esta matriz cruza todos os **testes de aceite (T#)** e **testes de controle de falha (TF#)** com os **requisitos (R#)** e **modos de falha (F#)** do projeto.

## Índice de requisitos

| ID | Requisito |
|----|-----------|
| R1 | Autenticação de usuário (login/logout) |
| R2 | Cadastro de usuário |
| R3 | Listagem e paginação de dados |
| R4 | Emissão e exportação de relatórios |
| R5 | Sistema de notificações |
| R6 | Upload de arquivos |
| R7 | Busca e filtros |

## Índice de modos de falha

| ID  | Modo de falha |
|-----|---------------|
| F01 | Senha aceita sem validação de complexidade |
| F02 | Sessão não expira após inatividade |
| F03 | Bloqueio de conta não acionado após tentativas falhas |
| F04 | Token JWT aceito após logout |
| F05 | E-mail duplicado aceito no cadastro |
| F06 | Campos obrigatórios aceitos em branco |
| F07 | Upload de foto sem validação de tipo de arquivo |
| F08 | Resultados não paginados com grande volume |
| F09 | Filtro de busca retorna dados de outro usuário |
| F10 | Ordenação por coluna numérica usa ordenação lexicográfica |
| F11 | Relatório gerado com dados desatualizados (cache obsoleto) |
| F12 | Exportação PDF falha em caracteres especiais |
| F13 | Relatório de datas exibe fuso horário incorreto |
| F14 | E-mail de confirmação não enviado após cadastro |
| F15 | Notificação push entregue sem conteúdo |
| F16 | Campos de login vulneráveis a SQL injection |
| F17 | Campo de busca vulnerável a XSS |
| F18 | API sem rate limiting |
| F19 | Relatório exportado com dados corrompidos |
| F20 | Usuário acessa dados fora de sua permissão |
| F21 | Reenvio de e-mail de confirmação não funciona |
| F22 | Token expirado não é rejeitado pela API |
| F23 | Upload sem limite de tamanho |
| F24 | Busca com caracteres especiais retorna erro 500 |
| F25 | Múltiplas sessões simultâneas sem controle |
| F26 | Campo numérico aceita valor muito grande (overflow) |
| F27 | Usuário acessa relatório de outro usuário pela URL |
| F28 | E-mail enviado com template inválido ou corrompido |
| F29 | Formulários sem proteção CSRF |
| F30 | Campo de data aceita formato inválido |
| F31 | Relatório de outro usuário acessível via ID na URL |
| F32 | Push duplicado enviado múltiplas vezes |
| F33 | Listagem exibe itens sem verificar permissão parcial |
| F34 | Campo numérico aceita string sem erro |
| F35 | Relatório gerado com campos nulos exibe exceção |

## Estados dos testes

| Símbolo | Significado |
|---------|-------------|
| A | Aprovado |
| I | Implementado |
| C | Em construção |
| P | Pendente |
| R | Reprovado |
| — | Não se aplica |

---

## Matriz de rastreabilidade

### Testes de aceite × Requisitos

| Teste | Descrição resumida | R1 | R2 | R3 | R4 | R5 | R6 | R7 |
|-------|-------------------|----|----|----|----|----|----|-----|
| T01 | Login com credenciais válidas | A | — | — | — | — | — | — |
| T02 | Login com credenciais inválidas | A | — | — | — | — | — | — |
| T03 | Cadastro completo de usuário | — | A | — | — | — | A | — |
| T04 | Listagem com paginação | — | — | A | — | — | — | A |
| T05 | Geração de relatório PDF | — | — | — | A | — | — | — |
| T06 | Envio de notificação por e-mail | — | — | — | — | A | — | — |
| T07 | Busca com filtros combinados | — | — | I | — | — | — | I |
| T08 | Upload de imagem de perfil | — | — | — | — | — | C | — |
| T09 | Logout e invalidação de sessão | C | — | — | — | — | — | — |
| T10 | Relatório com fuso horário | — | — | — | P | — | — | — |
| T16 | Exportação CSV | — | — | — | P | — | — | — |
| T17 | Notificação push | — | — | — | — | P | — | — |
| T18 | Acesso sem autenticação negado | A | — | — | — | — | — | — |
| T19 | Relatório com dados vazios | — | — | — | I | — | — | — |
| T20 | Cadastro com e-mail existente | — | A | — | — | — | — | — |
| T21 | Listagem vazia exibe mensagem | — | — | A | — | — | — | — |
| T22 | Upload de arquivo inválido | — | — | — | — | — | C | — |
| T23 | Relatório com caracteres especiais | — | — | — | P | — | — | — |
| T24 | Busca sem resultado | — | — | I | — | — | — | I |
| T25 | Sessão expirada redireciona | I | — | — | — | — | — | — |
| T31 | Timeout de requisição longa | — | — | P | — | — | — | — |
| T32 | Autenticação dois fatores | P | — | — | — | — | — | — |
| T33 | Log de ações do usuário | — | — | — | — | — | — | — |
| T34 | Configurações de privacidade | — | — | — | — | — | — | — |
| T35 | Dashboard com gráficos | — | — | — | P | — | — | — |



### Testes de controle de falha × Modos de falha

| Teste | Descrição resumida | F01 | F02 | F03 | F04 | F05 | F06 | F07 | F08 | F09 | F10 | F11 | F12 | F13 | F14 | F15 | F16 | F17 | F18 | F19 | F20 | F21 | F22 | F23 | F24 | F25 | F26 | F27 | F28 | F29 | F30 | F31 | F32 | F33 | F34 | F35 |
|-------|--------------------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| TF01 | Validação de senha fraca | A | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF02 | Expiração de sessão | — | A | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF03 | Brute force — bloqueio de conta | — | — | A | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF04 | Token pós-logout | — | — | — | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF05 | E-mail duplicado no cadastro | — | — | — | — | A | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF06 | Campos obrigatórios vazios | — | — | — | — | — | A | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF07 | Upload de arquivo malicioso | — | — | — | — | — | — | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF08 | Paginação com grande volume | — | — | — | — | — | — | — | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF09 | Isolamento de dados entre usuários | — | — | — | — | — | — | — | — | P | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF10 | Ordenação numérica correta | — | — | — | — | — | — | — | — | — | A | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF16 | SQL injection no login | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | P | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF17 | XSS no campo de busca | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | P | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF18 | Rate limiting de API | — | — | C | — | — | — | — | C | — | — | — | — | — | — | — | — | — | C | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF19 | Dados corrompidos no relatório | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | P | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF20 | Controle de acesso a dados | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | P | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF21 | Reenvio de e-mail de confirmação | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | P | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF22 | Token expirado rejeitado | — | — | — | A | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | A | — | — | — | — | — | — | — | — | — | — | — | — | — |
| TF23 | Limite de tamanho de upload | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | P | — | — | — | — | — | — | — | — | — | — | — | — |
| TF24 | Busca com caracteres especiais | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | P | — | — | — | — | — | — | — | — | — | — | — |
| TF25 | Sessão concorrente | — | P | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | P | — | — | — | — | — | — | — | — | — | — |
| TF31 | Acesso a relatório de outro usuário | — | — | — | — | — | — | — | — | P | — | — | — | — | — | — | — | — | — | — | P | — | — | — | — | — | — | P | — | — | — | P | — | — | — | — |
| TF32 | Push duplicado | — | — | — | — | — | — | — | — | — | — | — | — | — | — | P | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | P | — | — | — |
| TF33 | Listagem com permissão parcial | — | — | — | — | — | — | — | P | — | — | — | — | — | — | — | — | — | — | — | P | — | — | — | — | — | — | — | — | — | — | — | — | P | — | — |
| TF34 | Campo numérico com string | — | — | — | — | — | P | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | P | — |
| TF35 | Relatório com dados nulos | — | — | — | — | — | — | — | — | — | — | P | — | — | — | — | — | — | — | P | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | P |