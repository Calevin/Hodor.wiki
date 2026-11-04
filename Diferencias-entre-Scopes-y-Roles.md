## Diferencia
Mientras que un **Rol** define quién eres y qué puedes hacer tú como usuario, un **Scope** define qué tiene permitido hacer una **aplicación** (el Cliente) en tu nombre.

## Analogia
El dueño de una casa (el **Resource Owner**), le da una llave a un técnico de reparaciones (la **App/Cliente**).

* **Sin Scopes:** La llave abre todas las puertas. El técnico podría entrar a la cocina y tomarse la cerveza.
* **Con Scopes:** La llave es inteligente y solo abre el sótano (`api:read`) y permite cambiar un caño (`api:write`), pero tiene prohibido entrar a la cocina.

## Buenas practicas
Un error común es usar scopes para todo. La **buena práctica** dicta:

* Usa **Roles** (`ROLE_ADMIN`, `ROLE_USER`) para lógica de negocio interna del usuario.
* Usa **Scopes** (`api:read`) para contratos entre aplicaciones.

## A. Scopes de Identidad (`openid`, `profile`, `email`)

* **`openid`**: Es el scope mandatorio para OIDC. Le dice a Hodor: *"No solo quiero un token de acceso, también quiero un **ID Token** que certifique la identidad del usuario"*. Sin este scope, Hodor solo se comporta como OAuth2 puro, no como OpenID.
* **`profile`**: Solicita acceso a información básica del usuario (nombre, foto, etc.).

## B. Scopes Funcionales (`api:read`, `api:write`)

Son nombres arbitrarios que tú defines para limitar el radio de acción de los clientes.

* **`api:read`**: El cliente puede consultar datos (GET).
* **`api:write`**: El cliente puede crear o modificar datos (POST, PUT, DELETE).

## Tabla comparativa
| Concepto | Nivel      | Qué controla                                                                          | Quién lo define                                                    | Ejemplo                            |
|----------|------------|---------------------------------------------------------------------------------------|--------------------------------------------------------------------|------------------------------------|
| Scope    | Aplicación | Qué puede hacer una aplicación cliente sobre una API o recurso                        | Lo solicita la aplicación y lo aprueba el usuario o el IdP         | api.read, api.write, email, openid |
| Role     | Usuario    | Qué permisos internos o jerarquía tiene el usuario dentro del recurso (API o sistema) | Lo define el IdP o el sistema de usuarios (AD, base de datos, etc) | Admin, Client                      |