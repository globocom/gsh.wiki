# Configure GSH API with Auth0

To configure the GSH API using Auth0 as the authentication provider, first create an account with the provider. You can do this at: https://auth0.com/signup.

After your registration, login to Dashboard. After login, click the "+ Create Application" button in the upper right corner.

[[/images/tutorial-gsh-api-auth0-1.png]]

When creating the application, define a name (we use `gsh-tutorial` as an example) and select it as 'Single Page Web Applications'.

[[/images/tutorial-gsh-api-auth0-2.png]]

Finally, click "Create" to finish the application registration. After registration, a screen with the application data will be shown.

[[/images/tutorial-gsh-api-auth0-3.png]]

In the "Allowed Callback URLs" field, we will set the following information: `http://localhost: 30000`, if 30000 is your setting for **GSH_OIDC_CALLBACK_PORT**. If not, just enter the desired value.

[[/images/tutorial-gsh-api-auth0-4.png]]

Be sure to save changes by clicking "Save changes" at the bottom of the page.

Once you have saved your changes, make a note of the following information. They will be used to configure the GSH API.

* Domain: `GSH_OIDC_BASE_URL` and `GSH_OIDC_ISSUER` (ex: `https://gsh-demo.auth0.com`)
* Client ID: `GSH_OIDC_AUDIENCE` and `OIDC_AUTHORIZED_PARTY` (ex: `raP******3p19`)
* JSON Web Key Set (at `Advanced Settings > Endpoints`): `GSH_OIDC_CERTS` (ex: `https://gsh-demo.auth0.com/.well-known/jwks.json`)

Before generating the configuration file, it is still necessary to set up a MySQL database and generate the SSH keys. To generate the keys, use the following command:

```
ssh-keygen -t rsa -f ca_host_key
```

The `ca_host_key` file is the CA private key (`ca_private_key`), and the `ca_host_key.pub` file is the public key (`ca_public_key`). You will need the contents of these files to configure the GSH API. The contents of the `ca_host_key` file have multiple lines, to set it in the configuration JSON, put the lines in one line, separated with `\n`.

Example of original file content (multiline):
```
-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEA+P++D/Nco0HL4aO1bR1l9nYtBR4IDkWE6JA9oKkqks7tgwAD
...
jYCr2L+LUThahAKVSHDkIMk7i3skoAAmB2F0j6QLux9vW3+MD0cs
-----END RSA PRIVATE KEY-----
```

Example with content to put in configuration file `-----BEGIN RSA PRIVATE KEY-----\nMIIEowIBAAKCAQEA+P++D/Nco0HL4aO1bR1l9nYtBR4IDkWE6JA9oKkqks7tgwAD\n...\njYCr2L+LUThahAKVSHDkIMk7i3skoAAmB2F0j6QLux9vW3+MD0cs\n-----END RSA PRIVATE KEY-----`.

To use MySQL as a database, you can use the following [Managed Databases da Digital Ocean](https://www.digitalocean.com/products/managed-databases-mysql/). You must adapt the connection string to match the pattern described below:

```
user:password@tcp(domain.or.IP:3306)/database-name?charset=utf8&parseTime=True&multiStatements=true&tls=skip-verify
```

Once with this data, we will generate the following configuration file:

```
{
    "channel_size": 100,
    "workers_audit": 1,
    "workers_log": 1,

    "storage_driver": "mysql",
    "storage_max_attempts": 2,
    "storage_max_connections": 3,
    "storage_debug": false,
    "storage_uri": "user:password@tcp(domain.or.IP:3306)/database-name?charset=utf8&parseTime=True&multiStatements=true&tls=skip-verify",

    "ca_external": false,
    "ca_private_key": "-----BEGIN RSA PRIVATE KEY-----\nMIIEowIBAAKCAQEA+P++D/Nco0HL4aO1bR1l9nYtBR4IDkWE6JA9oKkqks7tgwAD\n...\njYCr2L+LUThahAKVSHDkIMk7i3skoAAmB2F0j6QLux9vW3+MD0cs\n-----END RSA PRIVATE KEY-----",
    "ca_public_key": "ssh-rsa AAAA...FUw== ca@example.com",
    "ca_signed_cert_duration": 600000000000,

    "oidc_base_url": "https://gsh-demo.auth0.com",
    "oidc_issuer": "https://gsh-demo.auth0.com",
    "oidc_audience": "raP******3p19",
    "oidc_authorized_party": "raP******3p19",
    "oidc_certs": "https://gsh-demo.auth0.com/.well-known/jwks.json",
    "oidc_realm": "oidc",
    "oidc_claim": "PreferredUsername",
    "oidc_claim_name": "nickname",
    "oidc_callback_port": "30000",

    "perm_admin": "admin@example.com",
    "casbin_uri": "user:password@tcp(domain.or.IP:3306)/database-name?charset=utf8&parseTime=True&multiStatements=true&tls=skip-verify"
}
```

This just saves the file named `config.json` and places it in the same directory where the GSH API binary will be. Then just execute the binary using `./gsh-api`.

```
# ./gsh-api
   ____    __
  / __/___/ /  ___
 / _// __/ _ \/ _ \
/___/\__/_//_/\___/ v3.3.10-dev
High performance, minimalist Go web framework
https://echo.labstack.com
____________________________________O/_______
                                    O\
⇨ http server started on [::]:8000
```

If you want to change the port that the GSH API uses, set this as a environment variable at binary startup, as shown in the following example:

```
# PORT=8888 ./gsh-api 

   ____    __
  / __/___/ /  ___
 / _// __/ _ \/ _ \
/___/\__/_//_/\___/ v3.3.10-dev
High performance, minimalist Go web framework
https://echo.labstack.com
____________________________________O/_______
                                    O\
⇨ http server started on [::]:8888
```