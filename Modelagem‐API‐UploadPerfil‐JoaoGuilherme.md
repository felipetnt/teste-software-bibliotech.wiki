# Modelagem de Teste de API — Particionamento de Equivalência (Upload de Imagem)

**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso:** CT-007  
**Teste de referência:** TF07 — Upload de foto sem validação de tipo de arquivo  
**Modo de falha controlado:** F07 — Upload de foto sem validação de tipo de arquivo  

### Descrição Detalhada das Partições de Equivalência (PE)

O campo de upload de foto de perfil deve aceitar exclusivamente formatos de imagens comuns e seguras. O domínio do arquivo enviado é dividido nas seguintes classes de equivalência com base em sua extensão/mime-type:

1. **CE1 — Extensões de Imagem Permitidas (Classe Válida)**:
   * **Regra**: Arquivos de imagem estática comuns do tipo raster em formatos declarados na regra de negócio (PNG, JPG, JPEG).
   * **Valores de Teste Recomendados**: `perfil.png`, `avatar.jpg`, `foto_leitor.jpeg`.
   * **Comportamento Esperado**: API aceita o upload, realiza o processamento e retorna HTTP 200 OK (ou HTTP 201 Created).

2. **CE2 — Extensões de Arquivos Executáveis (Classe Inválida)**:
   * **Regra**: Arquivos que representam scripts executáveis, binários ou códigos interpretados pelo sistema operacional, que apresentam alto risco de segurança.
   * **Valores de Teste Recomendados**: `script.exe`, `payload.sh`, `backdoor.bat`, `exploit.msi`.
   * **Comportamento Esperado**: API rejeita o upload por questão de segurança e retorna HTTP 400 Bad Request.

3. **CE3 — Outros Formatos e Documentos Não Permitidos (Classe Inválida)**:
   * **Regra**: Arquivos de texto, documentos de escritório ou outros formatos gráficos não previstos nas regras de negócio (como PDF, DOCX, SVG, WEBP).
   * **Valores de Teste Recomendados**: `documento.pdf`, `curriculo.docx`, `diagrama.svg`, `imagem.webp`.
   * **Comportamento Esperado**: API rejeita o arquivo informando que a extensão é incompatível e retorna HTTP 400 Bad Request.

---

### Tabela de Execução de Testes PE

| Classe | Descrição | Valores de Teste | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CE1** | Extensões válidas (PNG, JPG, JPEG) | `perfil.png`, `avatar.jpg`, `foto_leitor.jpeg` | Válida | Sucesso; salvar imagem (HTTP 200) |
| **CE2** | Arquivos executáveis/de script | `script.exe`, `payload.sh`, `backdoor.bat` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |
| **CE3** | Documentos ou formatos gráficos não suportados | `documento.pdf`, `curriculo.docx`, `imagem.webp` | Inválida | Rejeitar; retornar HTTP 400 Bad Request |

### Passos de Execução
1. Enviar uma requisição POST com formato multipart/form-data para o endpoint `/api/usuarios/upload-foto`.
2. Alternar o arquivo anexado ao campo `foto` com os arquivos das classes de equivalência CE1, CE2 e CE3.
3. Verificar o status code retornado pela API e a mensagem de validação no corpo da resposta.