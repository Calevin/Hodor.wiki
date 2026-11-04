## Ejemplos
| Scope          | Tipo                          | Descripción / Uso Principal                                                                |
|----------------|-------------------------------|--------------------------------------------------------------------------------------------|
| openid         | OIDC (Obligatorio)            | Indica que la app desea autenticar al usuario. Hace que el IdP devuelva un ID Token        |
| profile        | OIDC                          | Solicita información básica del perfil del usuario (nombre, apellido, etc)                 |
| email          | OIDC                          | Permite acceder al email del usuario.                                                      |
| phone          | OIDC                          | Permite acceder al numero de telefono del usuario.                                         |
| address        | OIDC                          | Permite acceder a la dirrección postal del usuario.                                        |
| offline_access | OIDC / OAuth 2.0              | Permite obtener un refresh token para renovar el access token sin volver a iniciar sesión. |
| api.read       | OAuth 2.0 (recurso protegido) | Permite leer datos de una API especifica                                                   |
| roles          | OIDC opcional                 | Solicita que los roles del usuario se incluyan en el token como claims                     |
|                |                               |                                                                                            |

*OIDC: OpenID Connect (OIDC) 
NOTA: Se pueden combinar por ejemplo `openid profile email api.read`