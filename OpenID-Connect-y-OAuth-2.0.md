## Definiciones
* OpenID Connect es un protocolo de autenticación (¿soy quien digo ser?) -> ID Token
* OAuth 2.0 es un protocolo de autorización (¿que puedo hacer?) -> Access Token

OpenID Connect permite a una **aplicación cliente** (por ejemplo un app web o una API) confiar la verificación de la identidad de un usuario a otro servicio de nominado **proveedor de identidades** (IdP). OpenID surge como resultado de añadir una capa de identidad sobre OAuth 2.0.

OAuth 2.0 permite a una **aplicación cliente** (por ejemplo un app web o una API) obtener acceso limitado a un *servicio protegido*, segun permisos de usuario (claims/roles) y entre aplicaciones (scopes) definidos en un **proveedor de identidades** (IdP), todo esto sin compartir credenciales. NOTA: Ambas aplicaciones deben estar registradas en el IdP

## Punto de vista de la aplicación "cliente"
Una **aplicación cliente** usa OpenID Connect para confiar la autenticación de un usuario en un **IdP**

El **IdP** emite un token de seguridad denominado **ID Token** con información básica del usuario autenticado.

La **aplicación cliente** usa el **ID Token** para establecer sesion local.

Tanto el **usuario** como la **aplicación cliente** deben confiar y estar registrados en el **IdP**

OAuth 2.0 permite a una **aplicación cliente** obtener acceso limitado a una **servicio protegido** sin compartir credenciales entre aplicaciones.

Para esto OAuth 2.0 añade el concepto de Resource Server (API o servicio protegido).

La **aplicación cliente** usa el **access token** para acceder a la API o servicio protegido.

El acceso es limitado por dos aspectos de seguridad importantes:
* Permisos consentidos por el **usuario** a la aplicación cliente sobre el servicio protegido (claims/roles)
* Permisos concedidos por el **servicio protegido** a la aplicación cliente (scopes)



