 Documentação API SQL Injection
POST /api/auth/login (Teste de Vulnerabilidade SQL Injection)

Endpoint de autenticação de usuários.
Nesta versão, a entrada do usuário pode ser explorada caso não haja tratamento adequado dos parâmetros.

Requisição

Headers:

Content-Type: application/json

Body:

{
  "email": "user@email.com",
  "password": "123456"
}
Exemplo de entrada maliciosa (SQL Injection)
{
  "email": "' OR 1=1 --",
  "password": "123"
}
Resposta esperada (caso vulnerável)
200 OK
{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "token": "jwt_token_exemplo"
}
Resposta segura (com validação corrigida)
401 Unauthorized
{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "LOGIN_INVALIDO"
}