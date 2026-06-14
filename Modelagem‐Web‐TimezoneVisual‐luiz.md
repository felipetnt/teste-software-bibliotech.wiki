# Modelagem de Teste Web — Tabela de Decisão (Ajuste de Relógio na UI)

**Técnica:** Tabela de Decisão (TD)  
**ID do Caso Base:** CT-009  
**Funcionalidade:** Exibição de Data e Hora na Interface do Usuário (UI)

---

## 1. Objetivo
Garantir que o sistema exiba a data e a hora corretas para o usuário final, adaptando-se automaticamente ao seu fuso horário local quando a permissão ou parâmetro de localização estiver ativo, e adotando um comportamento seguro (fallback) de exibir o horário do servidor (UTC) quando não estiver.

## 2. Pré-condições
* O servidor backend deve retornar todas as datas e horas no formato padrão **UTC** (Ex: ISO 8601).
* O usuário deve estar acessando uma página da aplicação web que contenha componentes visuais de relógio ou data.

## 3. Tabela de Decisão

| Condições e Ações | R1 | R2 |
| :--- | :---: | :---: |
| **Condições (Entradas)** | | |
| **C1** — Parâmetro de localização/fuso ativo no navegador? | Sim | Não |
| **Ações (Saídas Esperadas)** | | |
| **A1** — Converter e exibir data/hora para o fuso do usuário | **X** | |
| **A2** — Exibir data/hora padrão do servidor (UTC) | | **X** |

> **Nota:** A marcação **"X"** indica a ação que o sistema deve executar baseada na regra daquela coluna. Células vazias indicam que a ação não ocorre naquele cenário.

## 4. Casos de Teste Derivados (Cenários)

A partir da Tabela de Decisão acima, derivamos os seguintes cenários para execução:

### CT-009.1 (Regra R1): Ajuste para Fuso Local
* **Passos:** 
  1. Ativar a permissão de localização no navegador (ou garantir que o sistema identifique o fuso local).
  2. Acessar a página que exibe a data/hora.
* **Resultado Esperado:** A interface deve interceptar a data UTC do servidor e renderizá-la convertida exatamente para o fuso horário atual configurado no sistema operacional/navegador do usuário.

### CT-009.2 (Regra R2): Fallback para UTC
* **Passos:** 
  1. Bloquear a permissão de localização, mascarar o fuso horário via DevTools, ou simular um ambiente onde o fuso não pode ser identificado.
  2. Acessar a página que exibe a data/hora.
* **Resultado Esperado:** A interface deve exibir a data e hora originais enviadas pelo servidor (UTC), preferencialmente com um indicativo (ex: "UTC" ou "GMT") para que o usuário saiba em qual fuso a informação está baseada.