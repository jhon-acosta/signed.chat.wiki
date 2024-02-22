**Endpoint:** `GET {{api}}/v1/publico/usuarios`

**Respuesta:** Un array de objetos, cada uno representando un usuario de chat. Cada objeto incluye los campo `_id`, `username`, `avatar`, y `publicKey`.

***

**Endpoint:** `POST {{api}}/v1/publico/usuarios`

**Cuerpo de la solicitud:** Un objeto con los campos `avatar` y `username`.

**Respuesta:** Si el usuario ya existe, devuelve el mensaje 'Usuario existente, cargar clave privada'. Si el usuario es creado con éxito, devuelve un objeto con los campos `_id`, `username`, `avatar`, y `publicKey`.

***

**Endpoint:** `GET /:id/descargar/:tipo  -> {{api}}/v1/publico/usuarios/65d6bdb4d528f65ae525e3ca/descargar/clave-privada`

**Parámetros:** `id` (el ID del usuario de chat), `tipo` (puede ser 'clave-publica' o 'clave-privada').

**Respuesta:** Si el tipo de clave es inválido, devuelve el mensaje 'Tipo de clave no válido'. Si el usuario no se encuentra, devuelve el mensaje 'Usuario no encontrado'. Si todo es correcto, devuelve la clave solicitada como un archivo para descargar.

***
**Endpoint:** `POST /:id/reanudar-chat -> {{api}}/v1/publico/usuarios/65d6bdb4d528f65ae525e3ca/reanudar-chat`
**Parámetros:** `id` (el ID del usuario de chat).

**Cuerpo de la solicitud:** Un archivo que representa la clave privada del usuario.

**Respuesta:** Si el usuario no se encuentra, devuelve el mensaje 'Usuario no encontrado'. Si no se carga ninguna clave privada, devuelve el mensaje 'Clave privada no cargada'. Si la clave privada cargada no es válida, devuelve el mensaje 'Clave privada no válida'. Si todo es correcto, devuelve un objeto con los campos `_id`, `username`, `avatar`, y `publicKey`.