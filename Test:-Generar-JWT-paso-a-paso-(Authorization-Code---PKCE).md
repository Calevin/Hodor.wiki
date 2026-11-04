Para probarlo manualmente sin tener aún corriendo tu aplicación cliente en (por ejemplo) http://localhost:3000/callback:

Siendo el client_id: go-htmx-crud

### Paso 1: Generar el par PKCE (`code_verifier` y `code_challenge`)
```bash
# 1. Generar un code_verifier aleatorio (entre 43 y 128 caracteres)
VERIFIER="dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"

# 2. Generar el code_challenge derivado con SHA-256 en Base64 URL-safe (sin padding)
CHALLENGE=$(echo -n "$VERIFIER" | openssl dgst -sha256 -binary | base64 | tr '+/' '-_' | tr -d '=')

echo "Challenge: $CHALLENGE"
# Para este ejemplo el challenge resultante es:
# E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
```

### Paso 2: Iniciar la autorización en el navegador
Abre la siguiente [URL](http://localhost:8080/oauth2/authorize?response_type=code&client_id=go-htmx-crud&scope=openid%20profile&redirect_uri=http://localhost:3000/callback&code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM&code_challenge_method=S256) en el navegador (asumiendo que Hodor corre en el puerto 8080):

Desglose legible de la URL:
```bash
http://localhost:8080/oauth2/authorize?
response_type=code # Pedimos un code
&client_id=go-htmx-crud # el client debe estar registrado en el IdP
&scope=openid%20profile # Scopes
&redirect_uri=http://localhost:3000/callback # No es necesario que sea una url funcional
&code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM # el challenge generado en el paso 1
&code_challenge_method=S256 # metodo que uso para generar el challenge
```

1. Hodor te redirigirá a la vista de login (/login).
2. Ingresa con Usuario y Contraseña.
3. Serás redirigido a la pantalla de consentimiento (/oauth2/consent). Marcar los scopes (openid, profile) y acepta.
4. El navegador intentará redirigir a `http://localhost:3000/callback?code=XXXXX....` Aunque esa página dé error de conexión, copia el valor del parámetro `code` de la barra de direcciones.

### Paso 3: Intercambiar el código por el JWT
Ejecuta la siguiente llamada `curl` contra el endpoint de tokens, enviando las credenciales del cliente mediante HTTP Basic Auth y **IMPORTANTE** el `code_verifier` usado en el paso 1:
```bash
curl -X POST http://localhost:8080/oauth2/token \
  -u "go-htmx-crud:go-crud-secret" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=authorization_code" \
  -d "code=PEGA_AQUI_EL_CODE_COPIADO" \
  -d "redirect_uri=http://localhost:3000/callback" \
  -d "code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"
```
La respuesta será un JSON con access_token, id_token, refresh_token, token_type y expires_in.

