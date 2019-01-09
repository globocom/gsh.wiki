# UI Environment Variables

* **PORT**: Application port
* **GSH_AUTH_TYPE**: Type of authentication (only supports OPENID)
* **GSH_AUTH_RESOURCE**: OpenID Client ID
* **GSH_AUTH_CREDENTIALS_SECRET**: OpenID Client Secret
* **GSH_AUTH_REDIRECT**: OpenID Connect redirect URL
* **GSH_SESSION_STORE**: Mechanism used to save the session data and state used in the OpenID Connect flow (only supports COOKIE)
* **GSH_SESSION_STORE_AUTHENTICATION_SECRET**: Secret to authenticate data on session store (32 or 64 bytes)
* **GSH_SESSION_STORE_ENCRYPTION_SECRET**: Secret to encrypt data on session store (16, 24 or 32 bytes)
* **GSH_SESSION_STORE_AUTHENTICATION_SECRET_OLD** and **GSH_SESSION_STORE_ENCRYPTION_SECRET_OLD**: This env vars MUST be used at same time. Then MUST be used for key rotation.
* **GSH_AUTH_USERNAME_CLAIM**: Claim used to send has username to GSH API
* **GSH_API_ENDPOINT**: Complete gsh endpoint for certificate route (http://api.example.com/certificates)

```
export PORT=8888
export GSH_AUTH_TYPE=OPENID
export GSH_AUTH_REALM_URL="https://openid.exemple.com/auth/realms/example"
export GSH_AUTH_RESOURCE="gsh"
export GSH_AUTH_CREDENTIALS_SECRET="changeme"
export GSH_AUTH_REDIRECT=http://ui.example.com/auth/callback
export GSH_SESSION_STORE=COOKIE
export GSH_SESSION_STORE_AUTHENTICATION_SECRET="0123456789.0123456789.0123456789"
export GSH_SESSION_STORE_ENCRYPTION_SECRET="0123456789.0123456789.0123456789"
export GSH_AUTH_USERNAME_CLAIM="preferred_username"
export GSH_API_ENDPOINT=http://api.example.com/certificates
```