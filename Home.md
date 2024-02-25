## Documentación de rutas

### 1. `GET {{api}}/v1/publico/usuarios`
   + **Respuesta:** Un array de objetos, cada uno representando un usuario de chat. Cada objeto incluye los campo `_id`, `username`, `avatar`, y `publicKey`.
   + ![image](https://github.com/jhon-acosta/signed.chat/assets/59000752/98640842-9e14-4f7a-92a2-83ccb05dadcd)

***

### 2. `POST {{api}}/v1/publico/usuarios`
   + **Cuerpo de la solicitud:** Un objeto con los campos `avatar` y `username`.
   + **Respuesta:** Si el usuario ya existe, devuelve el mensaje 'Usuario existente, cargar clave privada'. Si el usuario es creado con éxito, devuelve un objeto con los campos `_id`, `username`, `avatar`, y `publicKey`.
   +  ![image](https://github.com/jhon-acosta/signed.chat/assets/59000752/1040ed3a-cb97-4df4-b791-c11637c7d034)
   +  ![image](https://github.com/jhon-acosta/signed.chat/assets/59000752/e982f80b-f038-4bab-a95a-91bfc90a8d73)
   + ## TODO: 
       - En la vistan principal al momento de ingresar un usuario el sistema valida si existe o no. En el caso de que no exista se crea y su proceso de ingreso en normal pero en el caso de que exista se tiene que validar en la funcion de creación para retirar el select de avatares y mostrar un input de carga de archivos que solo permita con extension `.pem` para poder cargar el archivo de carga privada y asi reanudar la sección en el chat se debe de apuntar al endpoint `3`. Se recomienda usar los [uploads](https://ant.design/components/upload). Tener en cuenta que en petciones exitosas la data recibida debe ser enviada al localStorage.

***

### 3. `POST /:id/reanudar-chat`
   + {{api}}/v1/publico/usuarios/65d6bdb4d528f65ae525e3ca/reanudar-chat
   + **Parámetros:** `id` (el ID del usuario de chat).
   + **Cuerpo de la solicitud:** Un archivo que representa la clave privada del usuario.

**Respuesta:** Si el usuario no se encuentra, devuelve el mensaje 'Usuario no encontrado'. Si no se carga ninguna clave privada, devuelve el mensaje 'Clave privada no cargada'. Si la clave privada cargada no es válida, devuelve el mensaje 'Clave privada no válida'. Si todo es correcto, devuelve un objeto con los campos `_id`, `username`, `avatar`, y `publicKey`.

***

### 4. `GET /:id/descargar/:tipo`
   + Ej: {{api}}/v1/publico/usuarios/65d6bdb4d528f65ae525e3ca/descargar/clave-privada
   + **Parámetros:** `id` (el ID del usuario de chat), `tipo` (puede ser 'clave-publica' o 'clave-privada').
   + **Respuesta:** Si el tipo de clave es inválido, devuelve el mensaje 'Tipo de clave no válido'. Si el usuario no se encuentra, devuelve el mensaje 'Usuario no encontrado'. Si todo es correcto, devuelve la clave solicitada como un archivo para descargar.
  + ## TODO: 
       - Se debe de crear un componente de descargue la cable publica o privada en base a usuario actual. Se recomienda usar un [dropdown](https://ant.design/components/dropdown) con dos entredas: descargar clave publica y otra descargar clave privada, ubicar la funcionalidad junto al nombre de usuario actual
       - ![image](https://github.com/jhon-acosta/signed.chat/assets/59000752/b4a5e6f1-64c4-4642-9fed-f2572cb61d7c)

***

