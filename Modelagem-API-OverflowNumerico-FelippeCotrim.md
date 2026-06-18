# Modelagem de Teste de API — Análise de Valor de Borda (Overflow Numérico)

**Técnica:** Análise de Valor de Borda (AVB)
**ID do Caso:** CT-044
**Modo de Falha Controlado:** F26 — Campo numérico aceita valor muito grande (overflow)

### Fronteiras Numéricas (Limite de Inteiro de 32-bit: 2.147.483.647)
| Classe/Borda | Campo | Valor de Teste | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| Limite Exato | quantidade | 2147483647 | Válida | Sucesso; processar valor (HTTP 200 OK) |
| Borda Externa | quantidade | 2147483648 | Inválida | Rejeitar; retornar HTTP 400 Bad Request |

***Legenda***: Tabela descritiva dos pontos de transição de estado da variável de entrada de estoque, mapeando a fronteira de decisão entre os dados válidos e o limite técnico do servidor.

***Descrição do Cenário de Teste***

O objetivo deste caso de teste é validar o comportamento do sistema quando submetido a limites numéricos críticos na variável quantidade. A técnica de Análise de Valor de Borda foca especificamente nos valores de transição do sistema para assegurar que o back-end trate dados extremos sem interromper a disponibilidade do serviço ou corromper o banco de dados.

Detalhamento das Fronteiras Analisadas
Limite Exato (Fronteira Interna): O valor 2147483647 representa o teto máximo absoluto para um número inteiro sinalizado de 32 bits. O sistema deve aceitar e processar essa quantidade com sucesso.

Borda Externa (Fronteira de Falha): O valor 2147483648 incrementa apenas uma unidade acima do limite permitido, forçando uma situação de estouro de memória numérico (Overflow). A aplicação deve atuar preventivamente através do validador periférico, rejeitando a requisição antes que a instrução SQL seja enviada ao banco de dados.