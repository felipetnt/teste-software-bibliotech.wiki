# Documentação da API — Validação de Unicidade de E-mail

### **POST /api/auth/register (Mecanismo de Validação)**
Regra de negócio voltada a impedir a criação de contas duplicadas com o mesmo endereço de e-mail no banco de dados do BiblioTech.

### Requisição
* **Headers:** `Content-Type: application/json`

### Respostas Esperadas
* **409 Conflict — Usuário Já Existente:**
```json
{
  "status": "erro",
  "mensagem": "E-mail já cadastrado",
  "codigoErro": "EMAIL_DUPLICADO",
  "timestamp": "2026-06-02T15:00:00Z"
}