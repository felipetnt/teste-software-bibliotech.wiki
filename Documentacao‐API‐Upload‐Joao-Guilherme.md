# Documentação da API — Upload de Foto de Perfil

### **POST /api/usuarios/upload-foto**
Permite o envio de imagens para personalização do avatar do usuário do acervo.

* **Headers:** `Content-Type: multipart/form-data`
* **Form-Data Body:**
    * `file`: arquivo binário (imagens restritas à whitelist `.png`, `.jpg`).

### Respostas Mapeadas
* **200 OK:** Upload realizado com sucesso.
* **400 Bad Request:** Extensão ou MIME Type inválido/bloqueado por segurança.