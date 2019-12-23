# Configure GSH API com Keycloak

Para configurar a GSH API utilizando como provedor de autenticação o [Keycloak](https://www.keycloak.org/), primeiro instale o mesmo. Você pode utilizar um [containner Docker](https://hub.docker.com/r/jboss/keycloak/) para isso.

Após a instalação, logue como administrador e vá no menu lateral "Clients". Depois de acionar o menu, clique em "Create" no canto superior direito.

Para preencher os campos de criação de cliente, estamos usando como "Client ID" o valor `gsh-tutorial` e em "Root URL" estamos usando o valor `http://localhost:30000`.

[[/images/tutorial-gsh-api-keycloak-1.png]]

Com esses dados preenchidos, basta clicar em "Save" para salvar. Uma vez que os dados estejam salvos, vamos verificar se o "Access Type" está configurado como público. Para isso, apenas confira o campo e caso não esteja como público, altere o valor.

[[/images/tutorial-gsh-api-keycloak-2.png]]

Para terminar a configuração, precisamos saber a informação de `realm` utilizada pelo Keycloak. Para extrairmos essa informação, basta irmos na aba "Instalation" e vermos o valor do campo "realm". No exemplo, seu valor é `gsh`.

[[/images/tutorial-gsh-api-keycloak-3.png]]

Com essas informações, vamos reunir os dados necessários para a configuração da GSH API.

* `GSH_OIDC_BASE_URL`: é a URL de acesso ao Keycloak (ex: `http://localhost:8080/auth/realms`)
* `GSH_OIDC_REALM`: é o `realm` configurado (ex: `gsh`)
* `GSH_OIDC_ISSUER`: é a URL do Keycloak (ex: `http://localhost:8080/auth/realms/gsh` - fique atento a presença do `realm` no final da URL)
* `GSH_OIDC_AUDIENCE` e `OIDC_AUTHORIZED_PARTY`: é o client ID configurado (ex: `gsh-tutorial`)
* `GSH_OIDC_CERTS`: é a URL onde estão as chaves. Esse é um caminho padrão para o Keycloak, basta substituir a sua URL (ex: `http://localhost:8080/auth/realms/gsh/protocol/openid-connect/certs` - fique atento a presença do `realm` na URL)
* `GSH_OIDC_CLAIM` e `GSH_OIDC_CLAIM_NAME`: esses são os campos que o GSH utilizará para extrair o nome de usuário. No keycloak, você pode usar os valores  `PreferredUsername` e `preferred_username`, respectivamente.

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