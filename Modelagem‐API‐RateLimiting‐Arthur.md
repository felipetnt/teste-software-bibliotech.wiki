# Modelagem de Teste de API — Análise de Valor Limite (AVL)

**Endpoint:** `POST /login`
**Técnica:** Análise de Valor Limite (Limite definido: 100 requisições por minuto)

| Índice | Regra / Condição | Valor Testado | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| CT01 | Abaixo do limite | 99 requisições | 200 OK — Requisição processada |
| CT02 | Exatamente no limite | 100 requisições | 200 OK — Requisição processada |
| CT03 | Acima do limite (Estouro) | 101 requisições | 429 Too Many Requests — Bloqueio |

{
  "status": "sucesso",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}