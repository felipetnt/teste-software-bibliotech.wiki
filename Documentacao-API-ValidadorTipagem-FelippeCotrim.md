# Documentação da API — Validador Estrito de Tipagem de Dados

Visão Geral do Endpoint
Este validador atua na camada de recepção de dados (borda externa) do sistema BiblioTech para assegurar que os dados enviados via requisições HTTP estejam em conformidade com os tipos primitivos definidos no esquema da aplicação. Ele bloqueia o processamento antes que tipos incompatíveis gerem exceções internas não tratadas no servidor (Internal Server Error).

Endpoint: POST /api/livros/cadastrar

Resposta Mapeada para Erro de Tipo (400 Bad Request):

* **Endpoint:** `POST /api/livros/cadastrar`
* **Resposta Mapeada para Erro de Tipo (400 Bad Request):**
```json
{
  "status": "erro",
  "mensagem": "Tipo de dado inválido enviado para o campo numérico",
  "codigoErro": "TIPAGEM_INVALIDA_STRING"
}
```

O mecanismo de segurança de dados deste endpoint implementa um filtro estrito de tipagem para campos numéricos (como ID, quantidade, ano de publicação ou páginas).

Quando um cliente ou integrador externo envia uma estrutura textual (String) em uma propriedade configurada estritamente para receber valores numéricos (inteiros ou decimais), o parser de desserialização intercepta o payload imediatamente.

***Impacto e Mitigação de Riscos***

Prevenção de Injeção e Payload Corrompido: Evita que textos maliciosos contornem a lógica de validação de negócios principal.

Consistência de Erros: Padroniza a resposta em um formato legível por máquinas, retornando explicitamente o código identificador TIPAGEM_INVALIDA_STRING.

Desempenho: Reduz o consumo de processamento ao rejeitar requisições inválidas logo no primeiro estágio do ciclo de vida da requisição HTTP.





