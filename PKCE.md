PKCE, que significa "Proof of Key Code Exchange" (Prueba de Intercambio de Código de Clave) y se pronuncia "pixy", es una extensión del protocolo OAuth 2.0 que ayuda a prevenir ataques de interceptación de código.

El [Flujo de código de autorización con PKCE de Auth0](https://auth0.com/docs/get-started/authentication-and-authorization-flow/authorization-code-flow-with-pkce) esta diseñado para proteger a las aplicaciones públicas (como aplicaciones móviles, de escritorio o SPA en JavaScript) que no pueden almacenar un **client secret** de forma segura.


## ¿Qué problema resuelve?

En el flujo tradicional de código de autorización, si un atacante intercepta el código de autorización mientras viaja por el navegador o el dispositivo, podría intercambiarlo por un _access_token_.

Para evitarlo, PKCE obliga a demostrar que la aplicación que solicita el token es exactamente la misma que inició la petición.

## Pasos del flujo PKCE
1. Generación del `code_verifier` y `code_challenge` (**en el cliente**):
* La aplicación genera una cadena secreta y aleatoria llamada `code_verifier` (entre 43 y 128 caracteres).
* Luego, aplica una función hash (generalmente `SHA-256`) al `code_verifier` para obtener el `code_challenge`.

2. Solicitud de autorización:
* La aplicación redirige al usuario al servidor de autorización enviando el `code_challenge` y el método de transformación (`code_challenge_method=S256`), además del `client_id` y `redirect_uri`

3. Autenticación del usuario:
* El usuario inicia sesión y otorga los permisos solicitados en la pantalla del proveedor de identidad.

4. Recepción del código de autorización:
* El servidor de autorización devuelve un `code` temporal a la URL de redirección de la aplicación.

5. Intercambio del código por el Token (Paso clave de PKCE):
* La aplicación hace una petición directa (_backend-to-server_) al endpoint de tokens enviando ese `code` y el `code_verifier` original (en texto plano).
* El servidor de autorización toma el `code_verifier` recibido, le aplica el mismo hash (`SHA-256`) y lo compara con el `code_challenge` que guardó en el paso 2.
* Si coinciden, valida que la app es legítima y entrega el `access_token` (y `refresh_token`). Si un atacante interceptó el código pero no tiene el `code_verifier`, la petición falla.

## Resumen de parámetros
| Parámetro  | Dónde se crea / usa  | Descripción  |
|---|---|---|
| `code_verifier` | Generado y guardado de forma segura en el cliente  | Cadena secreta aleatoria en texto plano.  |
| `code_challenge` | Enviado al servidor de autorización | Versión hash (`SHA-256`) del `code_verifier`. |
| `code` | Emitido por el servidor de autorización | Código temporal de un solo uso para pedir el token. |


---
## Links
https://blog.postman.com/what-is-pkce/