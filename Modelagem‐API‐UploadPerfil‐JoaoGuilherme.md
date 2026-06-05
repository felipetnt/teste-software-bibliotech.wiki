```markdown
# Modelagem de Teste de API — Particionamento de Equivalência (Upload)

**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso:** CT-007  
**Teste de referência:** TF07 — Upload de foto sem validação de tipo de arquivo  
**Modo de falha controlado:** F07 — Upload de foto sem validação de tipo de arquivo  

### Classes de Equivalência Mapeadas

| Classe | Campo | Extensão do Arquivo | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CE1** | foto | `perfil.png` | Válida | Sucesso; salvar imagem (HTTP 200) |
| **CE2** | foto | `script.exe` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |
| **CE3** | foto | `documento.pdf` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |