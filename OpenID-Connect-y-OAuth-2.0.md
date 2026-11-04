## Definiciones
* OpenID Connect es un protocolo de autenticación (¿soy quien digo ser?) -> ID Token
* OAuth 2.0 es un protocolo de autorización (¿que puedo hacer?) -> Access Token

OpenID Connect permite a una *aplicación cliente* (por ejemplo un app web o una API) confiar la verificación de la identidad de un usuario a otro servicio de nominado **proveedor de identidades** (IdP). OpenID surge como resultado de añadir una capa de identidad sobre OAuth 2.0.

OAuth 2.0 permite a una *aplicación cliente* (por ejemplo un app web o una API) obtener acceso limitado a un *servicio protegido*, segun permisos de usuario (claims/roles) y entre aplicaciones (scopes) definidos en un **proveedor de identidades** (IdP), todo esto sin compartir credenciales.