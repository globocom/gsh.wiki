# API Environment variables

GSH is compatible with environment variables and config files. To use config files, you need add keys without `GSH_` prefix. Environment variables have preference between keys on config files.


***

* **PORT**: Application port (only this config that not starts with `GSH_` prefix). Default: 8000
* **GSH_CHANNEL_SIZE**: Size of created channels for async delivery of events
* **GSH_WORKERS_AUDIT**: Number of workers processing audit events (workers pulling an event from the queue/channel and saving on the database)
* **GSH_WORKERS_LOG**: Number of workers processing log events (workers pulling an event from the queue/channel and saving on the database)

***

* **GSH_CA_EXTERNAL**: When enabled, gsh-api will use an external authority to sign the ssh certificate (only compatible with [Vault](https://www.vaultproject.io)).
* **GSH_CA_SIGNED_CERT_DURATION**: Certificate expiration in nanoseconds after creation (ex: `600000000000` 10 min)
* **GSH_CA_PRIVATE_KEY**: (local CA) OpenSSH CA Private Key without password (`ssh-keygen -f /tmp/ca`)
* **GSH_CA_PUBLIC_KEY**: (local CA) OpenSSH CA Public Key without password (Using previous command, `/tmp/ca.pub`)
* **GSH_CA_ENDPOINT**: (external CA) Vault endpoint (ex: `https://vault.example.com`)
* **GSH_CA_PUBLIC_KEY_URL**: (external CA) Vault public key URL for CA (ex: `/v1/ssh-client-signer/public_key`)
* **GSH_CA_SIGNER_URL**: (external CA) Vault signer URL for CA (ex: `/v1/ssh-client-signer/sign/gssh`)
* **GSH_CA_LOGIN_URL**: (external CA) Vault login URL (ex:/v1/auth/approle/login`)
* **GSH_CA_ROLE_ID**: (external CA) Vault role ID  (ex: `00000000-0000-0000-0000-00000000000`)
* **GSH_CA_EXTERNAL_SECRET_ID**: (external CA) Vault secret ID (ex: `00000000-0000-0000-0000-00000000000`)
***

* **GSH_STORAGE_DRIVER**: Driver used by GSH
* **GSH_STORAGE_URI**: DSN to connect on MySQL database (Another examples on [Go-sql-driver documentation](https://github.com/go-sql-driver/mysql#dsn-data-source-name)).
* **GSH_STORAGE_MAX_ATTEMPTS**: Maximum number of attempts the GSH must make to connect to the database after starting. This exists because the API can start faster than the database, so it waits a few times until the database starts before it fails.
* **GSH_STORAGE_MAX_CONNECTIONS**: Maximum number of connections the GSH must make open with the database.
* **GSH_STORAGE_DEBUG**: When enabled, the database driver prints out queries.
***

* **GSH_OIDC_BASE_URL**: OpenID Connect base URL used as provider (ex: `https://oidc.example.com/auth/realms`)
* **GSH_OIDC_REALM**: OpenID Connect realm used (ex: `oidc`)
* **GSH_OIDC_AUDIENCE**: OpenID Connect audience send on JWTs (ex: `gsh`)
* **GSH_OIDC_ISSUER**: OpenID Connect issuer send on JWTs (ex: `https://oidc.example.com/`)
* **GSH_OIDC_CERTS**: OpenID Connect endpoint with JWKs used to sign JWTs (ex: `https://oidc.example.com/.well-known/jwks.json`)
* **GSH_OIDC_CALLBACK_PORT**: Port to be used at gsh cli (ex: `30000`)
* **GSH_OIDC_CLAIM**: OpenID Connect claim read from JWTs to determine username on GSH CLI (ex: `PreferredUsername` or `Email`). Your value is the atribute name from JWT struct at GSH code (look [here](https://github.com/globocom/gsh/blob/master/api/handlers/jwt.go#L20)). **DEPRECATED**
* **GSH_OIDC_CLAIM_NAME**: OpenID Connect claim read from JWTs to determine username on GSH CLI (ex: `preferred_username` or `email`). Your value is the atribute name inside JWTs.
* **GSH_OIDC_AUTHORIZED_PARTY**: OpenID Connect authorized party sent on JWTs (ex: `gsh`)
***

* **GSH_PERM_ADMIN**: Users with admin permissions (this users can manipulate permissions)
* **GSH_CASBIN_URI**: DSN to permissions storage (can be same as GSH_STORAGE_URI)
***

Example (environment variables with local CA):
```
# General
export PORT=8000
export GSH_CHANNEL_SIZE=100
export GSH_WORKERS_AUDIT=1
export GSH_WORKERS_LOG=1

# storage
export GSH_STORAGE_DRIVER=mysql
export GSH_STORAGE_MAX_CONNECTIONS=3
export GSH_STORAGE_MAX_ATTEMPTS=2
export GSH_STORAGE_DEBUG=1
export GSH_STORAGE_URI='user:pass@tcp(127.0.0.1:3306)/gsh?charset=utf8&parseTime=True&multiStatements=true'

# local ca
export GSH_CA_EXTERNAL=0
export GSH_CA_PRIVATE_KEY='-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEA+P++D/Nco0HL4aO1bR1l9nYtBR4IDkWE6JA9oKkqks7tgwAD
...
jYCr2L+LUThahAKVSHDkIMk7i3skoAAmB2F0j6QLux9vW3+MD0cs
-----END RSA PRIVATE KEY-----'
export GSH_CA_PUBLIC_KEY='ssh-rsa AAAA...FUw== ca@example.com'
export GSH_CA_SIGNED_CERT_DURATION=600000000000

# openid connect
export GSH_OIDC_BASE_URL="https://oidc.example.com/auth/realms"
export GSH_OIDC_REALM="oidc"
export GSH_OIDC_AUDIENCE="gsh"
export GSH_OIDC_CLAIM="PreferredUsername"
export GSH_OIDC_CLAIM_NAME="preferred_username"
export GSH_OIDC_AUTHORIZED_PARTY="gsh"
export GSH_OIDC_ISSUER="https://oidc.example.com/"
export GSH_OIDC_CERTS="https://oidc.example.com/.well-known/jwks.json"
export GSH_OIDC_CALLBACK_PORT="30000"

# casbin
export GSH_PERM_ADMIN=admin@example.com
export GSH_CASBIN_URI='user:pass@tcp(127.0.0.1:3306)/gsh?charset=utf8&parseTime=True&multiStatements=true'
```


Example (environment variables with external CA):
```
# General
export PORT=8000
export GSH_CHANNEL_SIZE=100
export GSH_WORKERS_AUDIT=1
export GSH_WORKERS_LOG=1

# storage
export GSH_STORAGE_DRIVER=mysql
export GSH_STORAGE_MAX_CONNECTIONS=3
export GSH_STORAGE_MAX_ATTEMPTS=2
export GSH_STORAGE_DEBUG=1
export GSH_STORAGE_URI='user:pass@tcp(127.0.0.1:3306)/gsh?charset=utf8&parseTime=True&multiStatements=true'

# external ca
export GSH_CA_EXTERNAL=1
export GSH_CA_ENDPOINT="https://vault.example.com"
export GSH_CA_PUBLIC_KEY_URL="/v1/ssh-client-signer/public_key"
export GSH_CA_SIGNER_URL="/v1/ssh-client-signer/sign/gsh"
export GSH_CA_LOGIN_URL="/v1/auth/approle/login"
export GSH_CA_ROLE_ID="00000000-0000-0000-0000-00000000000"
export GSH_CA_EXTERNAL_SECRET_ID="00000000-0000-0000-0000-00000000000"
export GSH_CA_SIGNED_CERT_DURATION=600000000000

# openid connect
export GSH_OIDC_BASE_URL="https://oidc.example.com/auth/realms"
export GSH_OIDC_REALM="oidc"
export GSH_OIDC_AUDIENCE="gsh"
export GSH_OIDC_CLAIM="PreferredUsername"
export GSH_OIDC_CLAIM_NAME="preferred_username"
export GSH_OIDC_AUTHORIZED_PARTY="gsh"
export GSH_OIDC_ISSUER="https://oidc.example.com/"
export GSH_OIDC_CERTS="https://oidc.example.com/.well-known/jwks.json"
export GSH_OIDC_CALLBACK_PORT="30000"

# casbin
export GSH_PERM_ADMIN=admin@example.com
export GSH_CASBIN_URI='user:pass@tcp(127.0.0.1:3306)/gsh?charset=utf8&parseTime=True&multiStatements=true'
```

Example (config file with external CA - config/config.json):
```
{
    "channel_size": 100,
    "workers_audit": 1,
    "workers_log": 1,

    "storage_driver": "mysql",
    "storage_max_attempts": 2,
    "storage_max_connections": 3,
    "storage_debug": false,
    "storage_uri": "user:pass@tcp(127.0.0.1:3306)/gsh?charset=utf8&parseTime=True&multiStatements=true"

    "ca_external": true,
    "ca_endpoint": "https://vault.example.com",
    "ca_public_key_url": "/v1/ssh-client-signer/public_key",
    "ca_signer_url": "/v1/ssh-client-signer/sign/gsh",
    "ca_login_url": "/v1/auth/approle/login",
    "ca_role_id": "00000000-0000-0000-0000-00000000000",
    "ca_external_secret_id": "00000000-0000-0000-0000-00000000000",
    "ca_signed_cert_duration": 600000000000,

    "oidc_base_url": "https://oidc.example.com",
    "oidc_realm": "oidc",
    "oidc_audience": "gsh",
    "oidc_claim": "preferred_username",
    "oidc_claim_name": "PreferredUsername",
    "oidc_authorized_party": "gsh",
    "oidc_issuer": "https://oidc.example.com/",
    "oidc_certs": "https://oidc.example.com/.well-known/jwks.json",
    "oidc_callback_port": "30000",

    "perm_admin": "admin@example.com",
    "casbin_uri": "user:pass@tcp(127.0.0.1:3306)/gsh?charset=utf8&parseTime=True&multiStatements=true"
}
```