## CT-XXX — Título do caso de teste

**Técnica:** Partição de Equivalência | Análise de Valor de Borda | Tabela de Decisão
*(apagar as que não se aplicam)*

**Teste de referência:** T## ou TF## — descrição breve do teste

**Requisito coberto:** R## — descrição do requisito
*(preencher apenas para testes de aceite; apagar se for TF)*

**Modo de falha controlado:** F## — descrição do modo de falha
*(preencher apenas para testes de controle de falha; apagar se for T)*

---

### Pré-condições

- Descreva o estado do sistema antes da execução
- Liste os dados que precisam estar cadastrados previamente
- Indique se o usuário deve estar autenticado ou não

---

### Dados de entrada

*(Para PE e AVB — use a tabela abaixo)*

| Classe / Borda | Campo | Valor | Tipo | Resultado esperado |
|----------------|-------|-------|------|--------------------|
| CE1 / Borda 1  | nome do campo | valor | Válida / Inválida | o que deve acontecer |

*(Para TD — use a tabela abaixo)*

| Condições / Ações | Regra 1 | Regra 2 | Regra 3 |
|-------------------|:-------:|:-------:|:-------:|
| C1: descrição da condição | S | S | N |
| C2: descrição da condição | S | N | S |
| **A1: ação resultante** | ✓ | ✗ | ✗ |
| **A2: ação resultante** | ✗ | ✓ | ✓ |

---

### Passos de execução

1. Acessar [tela ou endpoint]
2. Preencher [campo] com [valor]
3. Acionar [botão ou requisição]
4. Observar o resultado

---

### Resultado esperado

Descreva objetivamente o comportamento correto do sistema para cada entrada ou regra.

---

### Resultado obtido

*(Preencher após execução. Deixar em branco até executar.)*

---

### Status

`P` Pendente — `C` Em construção — `I` Implementado — `A` Aprovado — `R` Reprovado

**Status atual:** P

---

### Responsável

Nome do integrante

### Data de execução

DD/MM/AAAA