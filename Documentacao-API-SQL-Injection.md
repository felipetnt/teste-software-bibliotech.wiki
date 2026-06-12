## Documentação da API

### Endpoint

POST /api/usuarios/cadastro

Validação responsável por identificar e bloquear tentativas de SQL Injection durante o cadastro de usuários.

### Respostas Mapeadas

#### 400 Bad Request

{
  "status": "erro",
  "mensagem": "Dados inválidos",
  "codigoErro": "SQL_INJECTION_DETECTADA"
}
