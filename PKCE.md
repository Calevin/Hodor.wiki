PKCE, que significa "Proof of Key Code Exchange" (Prueba de Intercambio de Código de Clave) y se pronuncia "pixy", es una extensión del protocolo OAuth 2.0 que ayuda a prevenir ataques de interceptación de código.

El [Flujo de código de autorización con PKCE de Auth0](https://auth0.com/docs/get-started/authentication-and-authorization-flow/authorization-code-flow-with-pkce) esta diseñado para proteger a las aplicaciones públicas (como aplicaciones móviles, de escritorio o SPA en JavaScript) que no pueden almacenar un **client secret** de forma segura.


## ¿Qué problema resuelve?

En el flujo tradicional de código de autorización, si un atacante intercepta el código de autorización mientras viaja por el navegador o el dispositivo, podría intercambiarlo por un _access_token_.

Para evitarlo, PKCE obliga a demostrar que la aplicación que solicita el token es exactamente la misma que inició la petición.

---
## Links
https://blog.postman.com/what-is-pkce/