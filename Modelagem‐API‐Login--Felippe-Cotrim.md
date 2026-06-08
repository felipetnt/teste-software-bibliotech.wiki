<html>
<body>
<!--StartFragment--><html><head></head><body><h3 data-path-to-node="55" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Modelagem de Teste de API — Análise de Valor Limite</h3><ul data-path-to-node="56" style="padding-inline-start: 32px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="56,0,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="56,0,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Endpoint:</b> <code data-path-to-node="56,0,0" data-index-in-node="10" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">POST /login</code></p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="56,1,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="56,1,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Técnica:</b> Análise de Valor Limite (AVL) focando no campo de Senha (mínimo de 8 caracteres exigidos por regra de negócio).</p></li></ul>

Índice | Valor Testado | Descrição | Resultado Esperado
-- | -- | -- | --
V1 | 7 caracteres | Tamanho inválido (Abaixo do limite) | Senha inválida
V2 | 8 caracteres | Tamanho válido (No limite exato) | Autenticado com sucesso
V3 | 9 caracteres | Tamanho válido (Acima do limite mínimo) | Autenticado com sucesso

</body></html><!--EndFragment-->
</body>
</html>