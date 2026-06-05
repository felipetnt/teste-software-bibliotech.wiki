# Documentação da API — Validador de Tipagem Temporal

### **POST /api/usuarios/registrar (Filtro Temporal)**
Mecanismo de parsing e validação semântica para impedir que datas inconsistentes corrompam o banco de dados.

### Respostas Mapeadas
* **400 Bad Request — Erro de Data:**
```json
{
  "status": "erro",
  "mensagem": "Formato de data incorreto ou inconsistente",
  "codigoErro": "DATA_INVALIDA"
}