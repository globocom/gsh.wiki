# Configure GSH API with G-Suite

**ATTENTION: Integration with G-Suite authentication is not directly supported by GSH main code. This is because authentication via Google requires a client secret key to be distributed. You can do this integration using Auth0 or Keycloak.**

If you still want to integrate GSH by authenticating directly with G-Suite, follow the steps below. Please note that the distributed client secret key is not treated as a secret [as metioned at Google documentation](https://developers.google.com/identity/protocols/OAuth2?hl=en#installed).

To set up the GSH API using G-Suite as your authentication provider, you must have access to [G-Suite Admin](https://admin.google.com) and have the ability to create or modify a project within [Google Developers Console](https://console.developers.google.com/) from your organization. The steps we will take to configure the GSH API as an application are also described in [G-Suite documentation](https://developers.google.com/identity/work/it-apps).

To begin the process, you must create a project in the [Google Developers Console](https://console.developers.google.com/). To do this, go to the [Console page](https://console.developers.google.com/projectcreate) and create a project if you do not already have a project to associate with the GSH API. For this example, let's create the project named `gsh-tutorial-project`.

[[/images/tutorial-gsh-api-gsuite-1.png]]

With the project created, we will create the consent screen in the [Google Developers Console](https://console.developers.google.com/apis/credentials). To do so, go to the page and click "Create Credentials". Another possibility is to go to the menu under "OAuth Consent Screen".

[[/images/tutorial-gsh-api-gsuite-2.png]]

[[/images/tutorial-gsh-api-gsuite-3.png]]

In this screen, we will select "User type" as `Internal` as shown in the following screen.

[[/images/tutorial-gsh-api-gsuite-4.png]]

We'll also check the configured scopes as well as the support email. In this example, we are using as application name `gsh-app-name`.

[[/images/tutorial-gsh-api-gsuite-5.png]]

[[/images/tutorial-gsh-api-gsuite-6.png]]

With the consent screen created, let's go back and create the credentials. To do this, we return to the [credential creation screen](https://console.developers.google.com/apis/credentials) and select "Create credentials". As an app type, we select "Other" and name it `gsh-app`.

[[/images/tutorial-gsh-api-gsuite-7.png]]

[[/images/tutorial-gsh-api-gsuite-8.png]]

When we set up the Oauth client, Developers Console creates a Client ID, which is a string as shown below:

```
927714030895-f7kn2ievj5cl7q6ojgom02e7332dtsvp.apps.googleusercontent.com
```

It also generates a client secret key, which although called secret, should be public due to the way Google implements its authentication flow (make a note of it). This done, let's go to [G-Suite Admin](https://admin.google.com), **Security > Advanced Settings** and finally 'Manage API Client Access'.

[[/images/tutorial-gsh-api-gsuite-9.png]]

In this screen, we fill in the "Name" with the Client ID obtained earlier and the API scopes like `openid, profile, email`. Finally, we click "Authorize".

[[/images/tutorial-gsh-api-gsuite-10.png]]

When a user uses GSH. the screen that will appear for her will be that of Google Accounts, as shown below:

[[/images/tutorial-gsh-api-gsuite-11.png]]

As a result, we have finished configuring G-Suite as the authentication provider for the GSH API. Next, let's look at how to configure the GSH API to use G-Suite.

* `GSH_OIDC_BASE_URL` and `GSH_OIDC_ISSUER`: is the endpoint of G-Suite authentication (`https://accounts.google.com`)
* `GSH_OIDC_AUDIENCE` and `OIDC_AUTHORIZED_PARTY`: is the Client ID (in this example `927714030895-f7kn2ievj5cl7q6ojgom02e7332dtsvp.apps.googleusercontent.com`)
* `GSH_OIDC_CERTS`: is where the public keys used by Google (at: `https://www.googleapis.com/oauth2/v3/certs`)
* `GSH_OIDC_REALM`: is the `realm` set, but is not used in this setting (leave with the value: `oidc`)
* `GSH_OIDC_CLAIM` and `GSH_OIDC_CLAIM_NAME`: These are the fields that GSH will use to extract the username. In G-Suite, you can use the value `email_verified` for both.
* `GSH_OIDC_CLIENT_SECRET`: is the secret key generated for this application (will be public).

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

    "oidc_base_url": "https://accounts.google.com",
    "oidc_issuer": "https://accounts.google.com",
    "oidc_audience": "927714030895-f7kn2ievj5cl7q6ojgom02e7332dtsvp.apps.googleusercontent.com",
    "oidc_authorized_party": "927714030895-f7kn2ievj5cl7q6ojgom02e7332dtsvp.apps.googleusercontent.com",
    "oidc_certs": "https://www.googleapis.com/oauth2/v3/certs",
    "oidc_realm": "oidc",
    "oidc_claim": "email",
    "oidc_claim_name": "email",
    "oidc_callback_port": "30000",
    "oidc_client_secret": "xD*********************Obj",

    "perm_admin": "admin@example.com",
    "casbin_uri": "user:password@tcp(domain.or.IP:3306)/database-name?charset=utf8&parseTime=True&multiStatements=true&tls=skip-verify"
}
```

Remember that when using G-Suite with email as your ID, you must put the mailing list of the team that will manage it under the `perm_admin` key, separated by spaces.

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