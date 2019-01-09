# API Environment variables

* **PORT**: Application port
* **GSH_CHANNEL_SIZE**: Size of created channels for async delivery of events
* **GSH_WORKERS_AUDIT**: Number of workers processing audit events (workers pulling an event from the queue/channel and saving on the database)
* **GSH_WORKERS_LOG**: Number of workers processing log events (workers pulling an event from the queue/channel and saving on the database)
* **GSH_CERT_DURATION**: Certificate expiration in nanoseconds (after creation)
* **GSH_CA_PRIVATE_KEY**: OpenSSH CA Private Key without password (`ssh-keygen -f /tmp/ca`)
* **GSH_CA_PUBLIC_KEY**: OpenSSH CA Public Key without password (Using previous command, `/tmp/ca.pub`)
* **GSH_STORAGE_MAX_ATTEMPTS**: Maximum number of attempts the GSH must make to connect to the database after starting. This exists because the API can start faster than the database, so it waits a few times until the database starts before it fails.
* **GSH_STORAGE_URI**: DSN to connect on MySQL database (Another examples on [Go-sql-driver documentation](https://github.com/go-sql-driver/mysql#dsn-data-source-name)).
* **GSH_STORAGE_DEBUG**: When enabled, the database driver prints out queries.
* **GSH_EXTERNAL_AUTHORITY**: When enabled, gsh-api will use an external authority to sign the ssh certificate.
* **GSH_VAULT_SECRET_ID**: Secret_id for AppRole authentication against Vault (only if using Vault as external authority).

```
export PORT=8000
export GSH_CHANNEL_SIZE=100
export GSH_WORKERS_AUDIT=1
export GSH_WORKERS_LOG=1
export GSH_CERT_DURATION=600000000000
export GSH_CA_PRIVATE_KEY='-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEA+P++D/Nco0HL4aO1bR1l9nYtBR4IDkWE6JA9oKkqks7tgwAD
...
jYCr2L+LUThahAKVSHDkIMk7i3skoAAmB2F0j6QLux9vW3+MD0cs
-----END RSA PRIVATE KEY-----'
export GSH_CA_PUBLIC_KEY='ssh-rsa AAAA...FUw== ca@example.com'
export GSH_STORAGE_MAX_ATTEMPTS=2
export GSH_STORAGE_URI='user:pass@tcp(127.0.0.1:3306)/gsh?charset=utf8&parseTime=True&multiStatements=true'
export GSH_STORAGE_DEBUG=1
```