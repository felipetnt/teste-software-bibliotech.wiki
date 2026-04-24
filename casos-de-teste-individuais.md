<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Casos de Teste — Modelagem Individual</h1>
<blockquote>
<p>Cada seção abaixo corresponde a uma <strong>página filha</strong> na wiki.<br>
Ao publicar na wiki do GitHub, crie uma página separada para cada CT, copiando apenas o bloco correspondente.</p>
</blockquote>
<hr>
<h1>CT-001 — Validação de complexidade de senha</h1>
<p><strong>Técnica:</strong> Partição de Equivalência</p>
<p><strong>Teste de referência:</strong> TF01 — Validação de complexidade de senha</p>
<p><strong>Modo de falha controlado:</strong> F01 — Senha aceita sem validação de complexidade</p>
<h3>Pré-condições</h3>
<ul>
<li>Usuário está na tela de cadastro</li>
<li>Nenhum usuário com o e-mail de teste já cadastrado</li>
</ul>
<h3>Dados de entrada</h3>

Classe | Campo "senha" | Valor | Tipo | Resultado esperado
-- | -- | -- | -- | --
CE1 | senha | Senha@123 | Válida | Aceitar; avançar para próxima etapa
CE2 | senha | senhafraca | Inválida | Rejeitar; exibir mensagem de complexidade
CE3 | senha | Ab1! | Inválida | Rejeitar; indicar mínimo de 8 caracteres
CE4 | senha | (vazio) | Inválida | Rejeitar; campo obrigatório
CE5 | senha | Senha@1! | Válida | Aceitar


<h3>Passos de execução</h3>
<ol>
<li>Para cada coluna, configurar o estado do template e o destinatário</li>
<li>Acionar o envio de e-mail via API ou trigger de evento</li>
<li>Verificar se o e-mail foi enviado ou se o erro correto foi registrado</li>
</ol>
<h3>Resultado esperado</h3>
<p>Apenas R1 envia o e-mail com sucesso. R2, R3 e R4 retornam o erro correspondente sem enviar mensagem ao usuário.</p>
<h3>Resultado obtido</h3>
<p><em>(a preencher após execução)</em></p>
<h3>Status</h3>
<p><strong>Status atual:</strong> P</p>
<h3>Responsável</h3>
<p>Integrante 7</p>
<h3>Data de execução</h3>
<p>—</p></body></html><!--EndFragment-->
</body>
</html>