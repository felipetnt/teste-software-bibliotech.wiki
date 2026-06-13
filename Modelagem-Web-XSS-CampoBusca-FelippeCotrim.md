# Modelagem de Teste Web — Particionamento de Equivalência (Sanitização XSS)

**Técnica:** Particionamento de Equivalência (PE)
**ID do Caso:** CT-045
**Modo de Falha Controlado:** F17 — Campo de busca vulnerável a XSS

* **CE1 (Busca Comum):** Inserir string alfanumérica comum (Retorna resultados ou string limpa).
* **CE2 (Payload Malicioso):** Inserir `<script>alert('xss')</script>` (Deve sanitizar/escapar a saída e não executar o alerta).