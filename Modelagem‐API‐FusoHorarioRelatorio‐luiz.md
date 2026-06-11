# Modelagem de Teste de API — Particionamento de Equivalência (Timezone)

**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso:** CT-004 (Fuso Horário)  
**Modo de Falha Controlado:** F13 — Relatório de datas exibe fuso horário incorreto  

### Classes de Equivalência Mapeadas
| Classe | Parâmetro Timezone | Entrada Esperada | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| CE1 | `America/Sao_Paulo` | UTC-3 | Válida | Converter timestamp do banco para UTC-3 |
| CE2 | `Europe/Lisbon` | UTC+1 | Válida | Converter timestamp do banco para UTC+1 |