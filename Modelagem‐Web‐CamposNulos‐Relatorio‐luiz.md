# Modelagem de Teste Web — Tabela de Decisão (Tratamento de Dados Vazios na UI)

**Contexto do Sistema:** Biblioteca Tech (Geração de Relatórios)  
**Técnica:** Tabela de Decisão (TD)  
**ID do Caso Base:** CT-035  
**Modo de Falha Controlado:** F35 — Relatório gerado com campos nulos exibe exceção

---

## 1. Objetivo
Garantir que a interface da Biblioteca Tech consiga renderizar as tabelas de relatórios corretamente mesmo quando o banco de dados retornar campos vazios ou nulos (ex: um empréstimo ativo que ainda não possui "Data de Devolução"). O sistema deve tratar essa ausência de dados de forma amigável, exibindo um texto de *fallback* (como "N/A" ou "—"), evitando que a tela quebre ou exiba erros técnicos (exceções) para o usuário final.

## 2. Tabela de Decisão

| Condições e Ações | Regra 1 (Dado Preenchido) | Regra 2 (Dado Nulo no Banco) |
| :--- | :---: | :---: |
| **Condições (Entradas)** | | |
| **C1** — O campo possui valor válido? | Sim | Não |
| **Ações (Saídas Esperadas)** | | |
| **A1** — Exibir o valor original na tabela | **X** | |
| **A2** — Substituir por "N/A" ou "—" sem quebrar a UI | | **X** |

> **Nota:** A marcação **"X"** indica a ação que o sistema deve executar baseada na regra daquela coluna. Células vazias indicam que a ação não ocorre naquele cenário.

---

## 3. Casos de Teste Derivados (Cenários de Execução)

A partir da Tabela de Decisão acima, derivamos os seguintes cenários práticos para a validação do Modo de Falha **F35**:

### 🟢 CT-035.1 (Regra 1): Renderização de Campo Preenchido
* **Passos:** 1. Acessar a tela de relatórios na interface da Biblioteca.
  2. Gerar uma busca/relatório onde os registros possuem os dados completos (ex: um livro com autor, edição e editora devidamente cadastrados).
* **Resultado Esperado:** A tabela na interface deve renderizar perfeitamente, exibindo os valores originais e exatos retornados pelo backend para cada respectiva coluna.

### 🟡 CT-035.2 (Regra 2): Tratamento de Campo Nulo (Fallback Visual)
* **Passos:** 1. Acessar a tela de relatórios na interface da Biblioteca.
  2. Gerar uma busca/relatório que contenha registros com campos sabidamente nulos no banco de dados (ex: um empréstimo em aberto, onde a "Data de Devolução Realizada" vem nula do backend).
* **Resultado Esperado:** A interface **não deve apresentar tela branca ou estourar exceções no console**. A célula correspondente ao dado nulo na tabela deve ser preenchida visualmente com um caractere amigável, como `"N/A"` ou `"—"`, mantendo o alinhamento e a integridade de todo o restante do relatório.