# Configure GSH API with Keycloak

To configure the GSH API using [Keycloak](https://www.keycloak.org/) as the authentication provider, first install it. You can use a [Docker containner](https://hub.docker.com/r/jboss/keycloak/) for this.

After installation, log in as administrator and go to the "Clients" side menu. After launching the menu, click "Create" in the upper right corner.

To fill in the client creation fields, we are using `Client ID` as the value `gsh-tutorial` and in `Root URL` we are using the value `http://localhost:30000`.

[[/images/tutorial-gsh-api-keycloak-1.png]]

With this data filled, just click "Save" to save. Once the data is saved, let's check if the "Access Type" is set to public. To do so, just check the field and if not as public, change the value.

[[/images/tutorial-gsh-api-keycloak-2.png]]

To finish the setup, we need to know the `realm` information used by Keycloak. To extract this information, just go to the "Instalation" tab and see the value of the "realm" field. In the example, its value is `gsh`.

[[/images/tutorial-gsh-api-keycloak-3.png]]

With this information, we will gather the data required for the GSH API configuration.

* `GSH_OIDC_BASE_URL`: is the keycloak access URL (ex: `http://localhost:8080/auth/realms`)
* `GSH_OIDC_REALM`: is the `realm` configured (ex: `gsh`)
* `GSH_OIDC_ISSUER`: is the keycloak access URL + `/auth/realms/` + `realm` (ex: `http://localhost:8080/auth/realms/gsh` - watch for `realm` at the end of the URL)
* `GSH_OIDC_AUDIENCE` and `OIDC_AUTHORIZED_PARTY`: is the client ID configured (ex: `gsh-tutorial`)
* `GSH_OIDC_CERTS`: is the URL where the keys are. This is a default path to Keycloak, just replace your URL. (ex: `http://localhost:8080/auth/realms/gsh/protocol/openid-connect/certs` - - watch for `realm` at the URL)
* `GSH_OIDC_CLAIM` and `GSH_OIDC_CLAIM_NAME`: These are the fields that GSH will use to extract the username. In keycloak you can use the values `PreferredUsername` and `preferred_username`, respectively.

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

    "oidc_base_url": "http://localhost:8080/auth/realms",
    "oidc_issuer": "http://localhost:8080/auth/realms/gsh",
    "oidc_audience": "gsh-tutorial",
    "oidc_authorized_party": "gsh-tutorial",
    "oidc_certs": "http://localhost:8080/auth/realms/gsh/protocol/openid-connect/certs",
    "oidc_realm": "gsh",
    "oidc_claim": "PreferredUsername",
    "oidc_claim_name": "preferred_username",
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