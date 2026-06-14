# Documentação da API — Invalidação de Sessão (Logout)

**Descrição:** Rota responsável por invalidar a sessão ativa do usuário. O token de autenticação utilizado na requisição é adicionado à *blacklist* (lista de revogação) do servidor, garantindo que ele não possa ser reaproveitado para acessos indevidos.

---

##  Detalhes da Requisição

* **Método HTTP:** `POST`
* **Endpoint:** `/api/auth/logout`
* **Autenticação:** Obrigatória

### Cabeçalhos (Headers) Necessários
A requisição exige que o token de acesso seja enviado no formato Bearer.

```http
Authorization: Bearer <seu_token_jwt_aqui>