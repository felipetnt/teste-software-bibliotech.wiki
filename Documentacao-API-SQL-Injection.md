<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem do Teste de API — SQL Injection</h1><h2>POST /api/usuarios/cadastro</h2><h3>Técnica Utilizada</h3><p>Particionamento de Equivalência</p><h3>Partições de Equivalência</h3>
Índice | Partição | Resultado Esperado
-- | -- | --
P1 | Dados válidos | Cadastro realizado com sucesso
P2 | Tentativa de SQL Injection | Dados inválidos

<h3>Caso de Teste</h3><p>Request:</p><pre><code class="language-json">{
  "email": "' OR '1'='1",
  "senha": "123456"
}
</code></pre><p>Resultado esperado:</p><pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Dados inválidos"
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>