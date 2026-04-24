<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem</h1>
<p>Esta página reúne os links para todos os casos de teste modelados pelo grupo, organizados por técnica.<br>
Cada link corresponde a uma <strong>página filha</strong> desta página na wiki.<br>
O template utilizado está disponível em <a href="https://claude.ai/chat/modelo-de-caso-de-teste">Modelo de Caso de Teste</a>.</p>
<hr>
<h2>Partição de Equivalência (PE)</h2>
<blockquote>
<p>Mínimo de 2 casos por integrante × 7 integrantes = <strong>14 casos</strong></p>
</blockquote>

ID | Título | Referência | Responsável | Status
-- | -- | -- | -- | --
CT-001 | Validação de complexidade de senha | TF01 / F01 | Integrante 1 | P
CT-002 | Unicidade de e-mail no cadastro | TF05 / F05 | Integrante 1 | P
CT-003 | Tamanho de página na listagem | T04 / R3 | Integrante 2 | P
CT-004 | Fuso horário do usuário no relatório | TF13 / F13 | Integrante 2 | P
CT-005 | Volume de registros na listagem | TF08 / F08 | Integrante 3 | P
CT-006 | Formato de e-mail no cadastro | TF05 / F05 | Integrante 3 | P
CT-007 | Tipo de arquivo no upload | TF07 / F07 | Integrante 4 | P
CT-008 | Permissão de acesso a relatório | TF27 / F27 | Integrante 4 | P
CT-009 | Status de conta no login | T01 / R1 | Integrante 5 | P
CT-010 | Intervalo de datas no relatório | T05 / R4 | Integrante 5 | P
CT-011 | Perfil de permissão na listagem | TF33 / F33 | Integrante 6 | P
CT-012 | Formato de data no cadastro | TF30 / F30 | Integrante 6 | P
CT-013 | Tipo de notificação no disparo | TF15 / F15 | Integrante 7 | P
CT-014 | Intervalo numérico em campo de valor | TF26 / F26 | Integrante 7 | P

</body></html><!--EndFragment-->
</body>
</html># Modelagem

Esta página reúne os links para todos os casos de teste modelados pelo grupo, organizados por técnica.  
Cada link corresponde a uma **página filha** desta página na wiki.  
O template utilizado está disponível em [[Modelo de Caso de Teste](https://claude.ai/chat/modelo-de-caso-de-teste)](./modelo-de-caso-de-teste).

---

## Partição de Equivalência (PE)

> Mínimo de 2 casos por integrante × 7 integrantes = **14 casos**

| ID | Título | Referência | Responsável | Status |
|----|--------|------------|-------------|--------|
| [[CT-001](https://claude.ai/chat/CT-001)](./CT-001) | Validação de complexidade de senha | TF01 / F01 | Integrante 1 | P |
| [[CT-002](https://claude.ai/chat/CT-002)](./CT-002) | Unicidade de e-mail no cadastro | TF05 / F05 | Integrante 1 | P |
| [[CT-003](https://claude.ai/chat/CT-003)](./CT-003) | Tamanho de página na listagem | T04 / R3 | Integrante 2 | P |
| [[CT-004](https://claude.ai/chat/CT-004)](./CT-004) | Fuso horário do usuário no relatório | TF13 / F13 | Integrante 2 | P |
| [[CT-005](https://claude.ai/chat/CT-005)](./CT-005) | Volume de registros na listagem | TF08 / F08 | Integrante 3 | P |
| [[CT-006](https://claude.ai/chat/CT-006)](./CT-006) | Formato de e-mail no cadastro | TF05 / F05 | Integrante 3 | P |
| [[CT-007](https://claude.ai/chat/CT-007)](./CT-007) | Tipo de arquivo no upload | TF07 / F07 | Integrante 4 | P |
| [[CT-008](https://claude.ai/chat/CT-008)](./CT-008) | Permissão de acesso a relatório | TF27 / F27 | Integrante 4 | P |
| [[CT-009](https://claude.ai/chat/CT-009)](./CT-009) | Status de conta no login | T01 / R1 | Integrante 5 | P |
| [[CT-010](https://claude.ai/chat/CT-010)](./CT-010) | Intervalo de datas no relatório | T05 / R4 | Integrante 5 | P |
| [[CT-011](https://claude.ai/chat/CT-011)](./CT-011) | Perfil de permissão na listagem | TF33 / F33 | Integrante 6 | P |
| [[CT-012](https://claude.ai/chat/CT-012)](./CT-012) | Formato de data no cadastro | TF30 / F30 | Integrante 6 | P |
| [[CT-013](https://claude.ai/chat/CT-013)](./CT-013) | Tipo de notificação no disparo | TF15 / F15 | Integrante 7 | P |
| [[CT-014](https://claude.ai/chat/CT-014)](./CT-014) | Intervalo numérico em campo de valor | TF26 / F26 | Integrante 7 | P |

---

## Análise de Valor de Borda (AVB)

> Mínimo de 2 casos por integrante × 7 integrantes = **14 casos**

| ID | Título | Referência | Responsável | Status |
|----|--------|------------|-------------|--------|
| [[CT-015](https://claude.ai/chat/CT-015)](./CT-015) | Comprimento da senha — borda mínima e máxima | TF01 / F01 | Integrante 1 | P |
| [[CT-016](https://claude.ai/chat/CT-016)](./CT-016) | Bloqueio de conta — borda em 10 tentativas | TF03 / F03 | Integrante 1 | P |
| [[CT-017](https://claude.ai/chat/CT-017)](./CT-017) | Itens por página — borda 1 e 100 | T04 / R3 | Integrante 2 | P |
| [[CT-018](https://claude.ai/chat/CT-018)](./CT-018) | Timeout de sessão — borda em 30 minutos | TF02 / F02 | Integrante 2 | P |
| [[CT-019](https://claude.ai/chat/CT-019)](./CT-019) | Tamanho de nome no PDF — borda 1 e 255 chars | TF12 / F12 | Integrante 3 | P |
| [[CT-020](https://claude.ai/chat/CT-020)](./CT-020) | Tamanho de upload — borda em 5 MB | TF23 / F23 | Integrante 3 | P |
| [[CT-021](https://claude.ai/chat/CT-021)](./CT-021) | Comprimento do campo de busca — borda máxima | TF24 / F24 | Integrante 4 | P |
| [[CT-022](https://claude.ai/chat/CT-022)](./CT-022) | Sessões simultâneas — borda no limite configurado | TF25 / F25 | Integrante 4 | P |
| [[CT-023](https://claude.ai/chat/CT-023)](./CT-023) | Valor numérico — borda máxima de inteiro 32-bit | TF26 / F26 | Integrante 5 | P |
| [[CT-024](https://claude.ai/chat/CT-024)](./CT-024) | Rate limit — borda em 100 requisições por minuto | TF18 / F18 | Integrante 5 | P |
| [[CT-025](https://claude.ai/chat/CT-025)](./CT-025) | Período de relatório — borda de 1 dia | T05 / R4 | Integrante 6 | P |
| [[CT-026](https://claude.ai/chat/CT-026)](./CT-026) | Expiração de token — borda no segundo exato | TF22 / F22 | Integrante 6 | P |
| [[CT-027](https://claude.ai/chat/CT-027)](./CT-027) | Paginação — borda na última página disponível | T04 / R3 | Integrante 7 | P |
| [[CT-028](https://claude.ai/chat/CT-028)](./CT-028) | Campo de e-mail — borda de comprimento máximo | TF05 / F05 | Integrante 7 | P |

---

## Tabela de Decisão (TD)

> Mínimo de 2 casos por integrante × 7 integrantes = **14 casos**

| ID | Título | Referência | Responsável | Status |
|----|--------|------------|-------------|--------|
| [[CT-029](https://claude.ai/chat/CT-029)](./CT-029) | Regras de autenticação de usuário | T01 / R1 | Integrante 1 | P |
| [[CT-030](https://claude.ai/chat/CT-030)](./CT-030) | Validação de upload de arquivo | TF07 / F07 | Integrante 1 | P |
| [[CT-031](https://claude.ai/chat/CT-031)](./CT-031) | Geração de relatório com filtros combinados | T05 / R4 | Integrante 2 | P |
| [[CT-032](https://claude.ai/chat/CT-032)](./CT-032) | Regras de bloqueio por força bruta | TF03 / F03 | Integrante 2 | P |
| [[CT-033](https://claude.ai/chat/CT-033)](./CT-033) | Permissão de acesso à listagem | TF33 / F33 | Integrante 3 | P |
| [[CT-034](https://claude.ai/chat/CT-034)](./CT-034) | Disparo de notificação push | TF15 / F15 | Integrante 3 | P |
| [[CT-035](https://claude.ai/chat/CT-035)](./CT-035) | Regras de cadastro de usuário | T03 / R2 | Integrante 4 | P |
| [[CT-036](https://claude.ai/chat/CT-036)](./CT-036) | Exportação de relatório por formato solicitado | T05 / R4 | Integrante 4 | P |
| [[CT-037](https://claude.ai/chat/CT-037)](./CT-037) | Controle de sessão concorrente | TF25 / F25 | Integrante 5 | P |
| [[CT-038](https://claude.ai/chat/CT-038)](./CT-038) | Reenvio de e-mail de confirmação | TF21 / F21 | Integrante 5 | P |
| [[CT-039](https://claude.ai/chat/CT-039)](./CT-039) | Acesso a dados por perfil de permissão | TF20 / F20 | Integrante 6 | P |
| [[CT-040](https://claude.ai/chat/CT-040)](./CT-040) | Validação de campos do formulário de busca | TF24 / F24 | Integrante 6 | P |
| [[CT-041](https://claude.ai/chat/CT-041)](./CT-041) | Proteção CSRF por tipo de formulário | TF29 / F29 | Integrante 7 | P |
| [[CT-042](https://claude.ai/chat/CT-042)](./CT-042) | Envio de e-mail por estado do template | TF28 / F28 | Integrante 7 | P |