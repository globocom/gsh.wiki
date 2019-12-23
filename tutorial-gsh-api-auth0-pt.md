# Configure GSH API com Auth0

Para configurar a GSH API utilizando como provedor de autenticação o Auth0, primeiro crie uma conta no provedor. Você pode fazer isso em: https://auth0.com/signup.

Após seu cadastro, faça o login no Dashboard. Após o login, clique no botão "+ Create Application" no canto superior direito.

[[/images/tutorial-gsh-api-auth0-1.png]]

Ao criar a aplicação, defina um nome (usamos como exemplo `gsh-tutorial`) e seeleciona no tipo como "Single Page Web Applications".

[[/images/tutorial-gsh-api-auth0-2.png]]

Finalmente, clique em "Create" para finalizar o cadastro da aplicação. Após o cadastro, uma tela com os dados da aplicação será mostrada. 

[[/images/tutorial-gsh-api-auth0-3.png]]

Em "Allowed Callback URLs", vamos configurar a seguinte informação: `http://localhost:30000`, se 30000 for a sua configuração para **GSH_OIDC_CALLBACK_PORT**. Caso não seja, só colocar o mesmo valor.

[[/images/tutorial-gsh-api-auth0-4.png]]

Não deixe de salvar as alterações clicando em "Save changes" no final da página.

Uma vez com as alterações salvas, tome nota das seguintes informações. Elas serão utilizadas para configurar a GSH API.

* Domain: `GSH_OIDC_BASE_URL` e `GSH_OIDC_ISSUER` (ex: `https://gsh-demo.auth0.com`)
* Client ID: `GSH_OIDC_AUDIENCE` e `OIDC_AUTHORIZED_PARTY` (ex: `raP******3p19`)
* JSON Web Key Set (disponível em `Advanced Settings > Endpoints`): `GSH_OIDC_CERTS` (ex: `https://gsh-demo.auth0.com/.well-known/jwks.json`)

Antes de gerar o arquivo de configuração, ainda é necessário configuar um banco de dados MySQL e gerar as chaves de SSH. Para gerar as chaves, utilize o comando a seguir:

```
ssh-keygen -t rsa -f ca_host_key
```

O arquivo `ca_host_key` é a chave privada da CA (`ca_private_key`), e o arquivo `ca_host_key.pub` é a chave pública (`ca_public_key`). Você precisará do conteúdo desses arquivos para configurar a GSH API. O conteúdo do arquivo `ca_host_key` possui múltiplas linhas, para configurar o mesmo no JSON de configuração, coloque as linhas em uma linhas só, separada com `\n`.

Exemplo de conteúdo original do arquivo:
```
-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEA+P++D/Nco0HL4aO1bR1l9nYtBR4IDkWE6JA9oKkqks7tgwAD
...
jYCr2L+LUThahAKVSHDkIMk7i3skoAAmB2F0j6QLux9vW3+MD0cs
-----END RSA PRIVATE KEY-----
```

Exemplo com o conteúdo que deve ser colocado no arquivo de configuração `-----BEGIN RSA PRIVATE KEY-----\nMIIEowIBAAKCAQEA+P++D/Nco0HL4aO1bR1l9nYtBR4IDkWE6JA9oKkqks7tgwAD\n...\njYCr2L+LUThahAKVSHDkIMk7i3skoAAmB2F0j6QLux9vW3+MD0cs\n-----END RSA PRIVATE KEY-----`.

Para utilizar o MySQL como banco de dados, você pode utilizar as [Managed Databases da Digital Ocean](https://www.digitalocean.com/products/managed-databases-mysql/). Você deve adaptar a string de conexão para corresponder ao padrão descrito a seguir:

```
usuário:senha@tcp(dominio.ou.ip:3306)/nome-do-banco?charset=utf8&parseTime=True&multiStatements=true&tls=skip-verify
```

Uma vez com esses dados, vamos gerar o seguinte arquivo de configuração:

```
{
    "channel_size": 100,
    "workers_audit": 1,
    "workers_log": 1,

    "storage_driver": "mysql",
    "storage_max_attempts": 2,
    "storage_max_connections": 3,
    "storage_debug": false,
    "storage_uri": "usuário:senha@tcp(dominio.ou.ip:3306)/nome-do-banco?charset=utf8&parseTime=True&multiStatements=true&tls=skip-verify",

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
    "casbin_uri": "usuário:senha@tcp(dominio.ou.ip:3306)/nome-do-banco?charset=utf8&parseTime=True&multiStatements=true&tls=skip-verify"
}
```

Com isso, basta salvar o arquivo com o nome `config.json` e colocar no mesmo diretório onde o binário da GSH API estará. Depois, basta executar o binário usando `./gsh-api`.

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

Caso queira alterar a porta que a GSH API utiliza, defina isso como uma variável na inicialização do binário, conforme mostrado no exemplo a seguir:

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