<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem do Teste de API – SQL Injection no Cadastro de Usuário</h1><h2>Endpoint</h2><p>POST /api/usuarios/cadastro</p><h2>Técnica Utilizada</h2><p>Particionamento de Equivalência</p>

<h2>Partições de Equivalência</h2>

| Índice | Partição | Descrição | Resultado Esperado |
|---------|----------|------------|-------------------|
| P1 | Dados válidos | E-mail e senha válidos | Cadastro realizado com sucesso |
| P2 | Tentativa de SQL Injection | Entrada contendo comandos SQL maliciosos | Dados inválidos |

<h2>Caso de Teste</h2>
<h3>CT-001 — SQL Injection</h3><p>Request</p><pre><code class="language-json">{
  "email": "' OR '1'='1",
  "senha": "123456"
}
</code></pre><p>Resultado esperado:</p><p>O sistema deve rejeitar a requisição e retornar uma mensagem informando que os dados são inválidos.</p></body></html><!--EndFragment-->
</body>
</html>