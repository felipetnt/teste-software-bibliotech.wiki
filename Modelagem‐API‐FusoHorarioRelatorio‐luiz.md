# Modelagem de Teste de API — Particionamento de Equivalência (Timezone)

**Contexto do Sistema:** Biblioteca Tech (Controle de empréstimos, devoluções e auditoria)  
**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso Base:** CT-004 (Fuso Horário)  
**Modo de Falha Controlado:** F13 — Relatório de datas exibe fuso horário incorreto

---

## 1. Objetivo
Validar se a API da Biblioteca Tech processa corretamente diferentes fusos horários solicitados pelo cliente. O particionamento de equivalência garante que testemos amostras de dados válidos e também o comportamento de segurança do sistema ao receber dados inválidos, assegurando que as datas dos registros (ex: `dataEmprestimo` e `dataDevolucao`) sejam sempre íntegras.

## 2. Classes de Equivalência Mapeadas

Para evitar testar todos os fusos horários do mundo (o que seria inviável), dividimos as entradas em grupos (classes) que devem ter o mesmo comportamento:

| Classe | Parâmetro (`X-Timezone`) | Tipo | Resultado Esperado |
| :--- | :--- | :---: | :--- |
| **CE1** | `America/Sao_Paulo` (UTC-3) | Válida | Converter timestamp do banco para o fuso UTC-3. |
| **CE2** | `Europe/Lisbon` (UTC+1 / UTC) | Válida | Converter timestamp do banco para o fuso local da Europa/Lisboa. |
| **CE3** | `America/Narnia` (Inexistente) | Inválida | Não quebrar a API (fallback). Converter para o padrão UTC. |
| **CE4** | *Nulo / Vazio* | Inválida | Adotar o comportamento padrão exibindo o horário do servidor (UTC). |

---

## 3. Casos de Teste Derivados (Cenários de Execução)

A partir das classes mapeadas acima, derivamos os cenários práticos para teste:

### 🟢 CT-004.1: Consulta com Fuso Horário Válido (Cobre CE1 e CE2)
* **Passos:** Fazer uma requisição `GET` para uma rota de relatório da biblioteca, enviando o header `X-Timezone` com um valor real do banco *TZ* (ex: `America/Sao_Paulo`).
* **Resultado Esperado:** Status `200 OK`. O payload deve retornar as datas dos livros/eventos convertidas perfeitamente para o offset correspondente ao fuso solicitado.

### 🔴 CT-004.2: Tratamento de Fuso Horário Inválido (Cobre CE3 e CE4)
* **Passos:** Fazer uma requisição `GET` enviando um header vazio, mal formatado ou com um local inexistente (ex: `X-Timezone: Narnia/Castelo`).
* **Resultado Esperado:** A API deve tratar o erro silenciosamente (Status `200 OK`) ou retornar erro de validação (Status `400 Bad Request`), dependendo da regra de negócio. O fundamental é que **a aplicação não deve sofrer crash (erro 500)** e, se retornar dados, os horários devem estar no formato de segurança `UTC`.