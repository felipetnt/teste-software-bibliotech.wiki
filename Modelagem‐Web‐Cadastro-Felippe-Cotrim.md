<html>
<body>
<!--StartFragment--><html><head></head><body><h3 data-path-to-node="99" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Modelagem de Teste Web — Tabela de Decisão (Tela de Cadastro)</h3><p data-path-to-node="100" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Mapeamento das regras lógicas de interface baseadas nos campos do formulário web.</p>

Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05
-- | -- | -- | -- | -- | --
R1 — Nome preenchido | S | N | S | S | S
R2 — Email válido | S | S | N | S | S
R3 — Senha >= 8 caracteres | S | S | S | N | S
R4 — Confirmação = senha | S | S | S | S | N
Resultado esperado | Sucesso | Nome obg. | Email inv. | Senha inv. | Senhas dif.

</body></html><!--EndFragment-->
</body>
</html>