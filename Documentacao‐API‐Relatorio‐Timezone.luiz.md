# Documentação da API — Relatório com Conversor Dinâmico de Timezone

**Descrição:** Rota para buscar relatórios de auditoria. A API suporta a conversão dinâmica dos campos temporais retornados no payload baseando-se no fuso horário especificado pelo cliente. Se nenhum fuso for informado, o sistema adota o padrão UTC.

---

## 📌 Detalhes da Requisição

* **Método HTTP:** `GET`
* **Endpoint:** `/api/relatorios/auditoria`

### Cabeçalhos (Headers) Opcionais
Para que a conversão dinâmica do horário ocorra, o cliente deve enviar o fuso horário desejado no cabeçalho da requisição (no formato *TZ database name*).

```http
X-Timezone: America/Sao_Paulo

}