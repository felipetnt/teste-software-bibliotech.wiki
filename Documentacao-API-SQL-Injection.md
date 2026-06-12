HOME
# 📘 Documentação da API de Autenticação

## 📌 Visão geral

Esta API tem como objetivo demonstrar um sistema de autenticação de usuários com endpoints de login e registro.

Além disso, este projeto inclui uma demonstração educacional de vulnerabilidade de **SQL Injection**, explicando como ela ocorre e como pode ser corrigida.

---

## 🔧 Funcionalidades

- Cadastro de usuários
- Autenticação de login
- Demonstração de SQL Injection
- Correção de vulnerabilidade

---

## ⚠️ Aviso

Este projeto é exclusivamente educacional e tem como objetivo o estudo de segurança em aplicações web.
🔐 🟨 AUTENTICAÇÃO - LOGIN
# 🔐 POST /api/auth/login

## 📌 Descrição

Endpoint responsável pela autenticação de usuários no sistema utilizando email e senha.

---

## 📥 Request

```json
{
  "email": "user@email.com",
  "password": "123456"
}
📤 Response (sucesso)
{
  "message": "Login realizado com sucesso",
  "token": "jwt_token_exemplo"
}
💥 Demonstração de SQL Injection
📥 Exemplo de requisição maliciosa
{
  "email": "' OR 1=1 --",
  "password": "qualquer"
}
🧠 O que acontece internamente

A query vulnerável pode ser montada assim:

SELECT * FROM users 
WHERE email = '' OR 1=1 --' 
AND password = 'qualquer';
🚨 Explicação da falha
' OR 1=1 -- encerra a string do email
OR 1=1 sempre retorna verdadeiro
-- comenta o restante da query
Isso permite burlar a autenticação
⚠️ Resultado
Login pode ser realizado sem credenciais válidas
Falha crítica de segurança

---

# 📝 🟩 AUTENTICAÇÃO - REGISTRO

```md
# 📝 POST /api/auth/register

## 📌 Descrição

Endpoint responsável pelo cadastro de novos usuários no sistema.

---

## 📥 Request

```json
{
  "name": "João",
  "email": "joao@email.com",
  "password": "123456"
}
📤 Response
{
  "message": "Usuário criado com sucesso",
  "userId": 10
}
📌 Observação

Este endpoint não possui vulnerabilidade de SQL Injection neste estudo, pois serve apenas para cadastro básico de usuários.


---

# 🛡️ 🟥 SEGURANÇA E CORREÇÃO

```md
# 🛡️ Segurança e Correção da Vulnerabilidade

## 📌 Problema

A vulnerabilidade de SQL Injection ocorre quando a aplicação monta queries SQL utilizando concatenação direta de strings com dados do usuário.

---

## ❌ Exemplo de código vulnerável

```sql
SELECT * FROM users WHERE email = '$email' AND password = '$password';
⚠️ Riscos
SQL Injection
Acesso não autorizado ao sistema
Vazamento de dados sensíveis
Comprometimento da autenticação
✅ Solução (Query parametrizada)
Exemplo em Node.js:
db.query(
  "SELECT * FROM users WHERE email = ? AND password = ?",
  [email, password],
  (err, result) => {
    if (result.length > 0) {
      // login autorizado
    } else {
      // login inválido
    }
  }
);