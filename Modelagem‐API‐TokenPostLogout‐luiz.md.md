# Modelagem de Teste de API — Particionamento de Equivalência (Lista Negra de Tokens)

**Contexto do Sistema:** Biblioteca Tech (Segurança e Autenticação)  
**Técnica:** Particionamento de Equivalência (PE)  
**ID do Caso Base:** CT-004  
**Modo de Falha Controlado:** F04 — Token JWT aceito após logout

---

## 1. Objetivo
Garantir a integridade do sistema de autenticação da Biblioteca Tech, validando se a API bloqueia corretamente o acesso a rotas protegidas quando um usuário tenta utilizar um token JWT que já foi invalidado (adicionado à *blacklist*) após um procedimento de logout.

## 2. Classes de Equivalência (PE)

| Classe | Estado do Token | Valor de Teste | Tipo | Resultado Esperado |
| :--- | :--- | :--- | :---: | :--- |
| **CE1** | Token Ativo | `Bearer jwt_ativo_123` | Válida | Permitir acesso (HTTP 200 OK) |
| **CE2** | Token Revogado | `Bearer jwt_descartado_456` | Inválida | Rejeitar; retornar HTTP 401 Unauthorized |

---

## 3. Casos de Teste Derivados (Cenários de Execução)

A partir das duas classes estipuladas na modelagem, derivamos os seguintes cenários práticos para a validação do Modo de Falha **F04**:

### 🟢 CT-004.1 (Classe CE1): Acesso com Token Ativo e Válido
* **Passos:** 
  1. Autenticar um usuário no sistema da biblioteca para gerar um token JWT fresco.
  2. Enviar uma requisição para uma rota protegida (ex: consultar acervo ou realizar empréstimo) passando este token válido no cabeçalho `Authorization`.
* **Resultado Esperado:** O sistema deve reconhecer o token como válido e **Permitir o acesso**, retornando o status HTTP **200 OK**.

### 🔴 CT-004.2 (Classe CE2): Acesso com Token Revogado (Blacklist)
* **Passos:** 
  1. Utilizar um token de um usuário que acabou de realizar a operação de logout na API (inserindo-o na lista negra).
  2. Enviar uma requisição para uma rota protegida passando este mesmo token inativo no cabeçalho `Authorization`.
* **Resultado Esperado:** O sistema deve verificar a lista negra, identificar a violação e **Rejeitar a requisição**, barrando o acesso e retornando o status HTTP **401 Unauthorized**.