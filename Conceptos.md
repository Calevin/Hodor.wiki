| Entidad                                        | Nombre Técnico       | Rol Principal                                                                    |
|------------------------------------------------|----------------------|----------------------------------------------------------------------------------|
| Usuario (End-User)                             | Resource Owner       | Persona que se autentica e interactúa con la aplicación.                         |
| Aplicación Cliente (Relying Party / Client)    | OAuth Client         | Solicita tokens al IdP para identificar al usuario y acceder a recursos.         |
| Proveedor de Identidad (OpenID Provider / IdP) | Authorization Server | Autentica al usuario y emite los tokens (ID Token, Access Token, Refresh Token). |
| API Protegida (Resource Server)                | Protected Resource   | Verifica los tokens y provee acceso a datos protegidos.                          |