# Configure GSH API com G-Suite

**ATENÇÃO: A integração com a autenticação via G-Suite não é suportada diretamente pelo código do GSH. Isso ocorre pois a autenticação via Google necessita que uma chave secreta de cliente seja distribuída. Você pode fazer essa integração usando o Auth0 ou Keycloak.**

Caso mesmo assim, queira integrar o GSH autenticando diretamente com o G-Suite, siga os passos descritos a seguir. Saiba que a chave secreta de cliente distribuída não é tratada como um segredo [conforme a documentação do Google](https://developers.google.com/identity/protocols/OAuth2?hl=pt_BR#installed).

Para configurar a GSH API utilizando como provedor de autenticação o G-Suite, você deverá ter acesso ao [Admin](https://admin.google.com) do mesmo e deve ter a capacidade de criar ou modificar um projeto dentro do [Google Developers Console](https://console.developers.google.com/) da sua organização. Os passos que faremos para configurar a GSH API como aplicação também estão descritos na [documentação do G-Suite](https://developers.google.com/identity/work/it-apps).

Para iniciar o processo, você deve criar um projeto no [Google Developers Console](https://console.developers.google.com/). Para isso, vá para a página da [Console](https://console.developers.google.com/projectcreate) e crie um projeto caso não possua ainda um projeto para associar à GSH API. Para esse exemplo, vamos criar o projeto de nome `gsh-tutorial-project`.

[[/images/tutorial-gsh-api-gsuite-1.png]]

Com o projeto criado, vamos criar a tela de consentimento no [Google Developers Console](https://console.developers.google.com/apis/credentials). Para isso, vá na página e clique em "Criar credenciais". Outra possibilidade é ir no menu em "Tela de Consentimento OAuth".

[[/images/tutorial-gsh-api-gsuite-2.png]]

[[/images/tutorial-gsh-api-gsuite-3.png]]

Nessa tela, vamos selecionar o "User type" como `Interno` conforme mostrado na tela a seguir.

[[/images/tutorial-gsh-api-gsuite-4.png]]

Também vamos verificar os escopos configurados, assim como o email para suporte. Nesse exemplo, estamos usando como nome do aplicativo `gsh-app-name`.

[[/images/tutorial-gsh-api-gsuite-5.png]]

[[/images/tutorial-gsh-api-gsuite-6.png]]

Com a tela de consentimento criada, vamos voltar e criar as credenciais. Para isso, voltamos a [tela de criação de credenciais](https://console.developers.google.com/apis/credentials) e selecionamos "Criar credenciais". Como tipo de aplicativo, selecionamos "Outro" e colocamos como nome `gsh-app`.

[[/images/tutorial-gsh-api-gsuite-7.png]]

[[/images/tutorial-gsh-api-gsuite-8.png]]

Quando configuramos o cliente Oauth, o Developers Console cria um ID de Cliente, que é uma string conforme a mostrada a seguir:

```
927714030895-f7kn2ievj5cl7q6ojgom02e7332dtsvp.apps.googleusercontent.com
```

Ele também gera uma chave secreta de cliente, que embora seja chamada de secreta, deverá ser pública devido a forma com que o Google implementa seu fluxo de autenticação (tome nota dela). Feito isso, vamos no [Admin do G-Suite](https://admin.google.com), em **Segurança > Configurações Avançadas** e finalmente em "Gerenciar acesso de cliente de API'.

[[/images/tutorial-gsh-api-gsuite-9.png]]

Nessa tela, preenchemos o "Nome do Cliente" com o ID obtido anteriormente e os escopos da API como `openid,profile,email`. Para terminar, clicamos em "Autorizar".

[[/images/tutorial-gsh-api-gsuite-10.png]]

Quando um usuário usar o GSH. a tela que aparecerá para ela será a do Google Accounts, conforme a mostrada a seguir:

[[/images/tutorial-gsh-api-gsuite-11.png]]

Com isso, finalizamos a configuração do G-Suite como provedor de autenticação para a GSH API. A seguir, vamos ver como configurar a GSH API para utilizar o G-Suite.

* `GSH_OIDC_BASE_URL` e `GSH_OIDC_ISSUER`: é o endpoint da autenticação do G-Suite (`https://accounts.google.com`)
* `GSH_OIDC_AUDIENCE` e `OIDC_AUTHORIZED_PARTY`: é o ID de cliente (nesse exemplo: `927714030895-f7kn2ievj5cl7q6ojgom02e7332dtsvp.apps.googleusercontent.com`)
* `GSH_OIDC_CERTS`: é o caminho onde estão as chaves públicas usadas pelo Google (em: `https://www.googleapis.com/oauth2/v3/certs`)
* `GSH_OIDC_REALM`: é o `realm` configurado, mas não é usado nessa configuração (deixe com o valor: `oidc`)
* `GSH_OIDC_CLAIM` e `GSH_OIDC_CLAIM_NAME`: esses são os campos que o GSH utilizará para extrair o nome de usuário. No G-Suite, você pode usar o valor `email_verified` para ambos.
* `GSH_OIDC_CLIENT_SECRET`: é a chave secreta gerada para essa aplicação.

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
    "casbin_uri": "usuário:senha@tcp(dominio.ou.ip:3306)/nome-do-banco?charset=utf8&parseTime=True&multiStatements=true&tls=skip-verify"
}
```

Lembre-se que ao utilizar o G-Suite com o email como identificação, você deve colocar a lista de emails da equipe que administrará o mesmo dentro da chave `perm_admin`, separados com espaço.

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