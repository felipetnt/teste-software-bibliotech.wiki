# Documentação da API — Conversor Dinâmico de Timezone

* **Endpoint:** `GET /api/relatorios/auditoria`  
* **Headers:** `X-Timezone: America/Sao_Paulo`  
* **Resultado:** O payload retorna os campos temporais formatados segundo a ISO local do cliente e não o horário bruto UTC do servidor.