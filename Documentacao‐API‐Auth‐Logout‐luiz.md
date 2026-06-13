# Documentação da API — Invalidação de Sessão (Logout)

* **Endpoint:** `POST /api/auth/logout`  
* **Descrição:** Adiciona o token utilizado na requisição atual à blacklist do servidor para impedir reutilização criminosa.  
* **Resposta Esperada ao tentar reusar o token (401 Unauthorized):**
```json
{
  "status": "erro",
  "mensagem": "Token inválido ou sessão já encerrada",
  "codigoErro": "TOKEN_REVOGADO_BLACKLIST"
}