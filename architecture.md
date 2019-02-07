## Architecture

This page describes in high level how GSH works and how the components work.

- **GSH API** (git `api` folder) is responsible for authenticating and authorizing (via OpenID Connect) users who want to access some host using OpenSSH. The information provided via OpenID Connect is processed in the API to verify that the user can access the host and with which user the user can access.
After the validations, a certificate is issued and made available to the user for access to the requested host.

- **GSH UI Client** (git `ui` folder) is responsible for communicating with the GSH API and performing the certificate requests. The UI client authenticate using OpenID Connect and sends JWT to GSH API on requests. The GSH UI Client is a simple web interface that users can use the certificates issued by the GSH API without having to install the GSH CLI client.

- **GSH CLI Client** (git `cli` folder) is responsible for communicating with the GSH API and performing the certificate requests. The CLI client also has the flow that enables the client to authenticate locally using the terminal (via OpenID Connect). The CLI client allows different configurations (targets) and automates entire certificate request and connection flow on the remote hosts.

- **GSH Command** (git `command` folder) is responsible for making auditing of the commands executed on the servers possible. When generating a certificate, the GSH API can include the force-command attribute where the OpenSSH server will run the GSH Command. This binary will send all the commands to the GSH API making it possible to audit everything that was done using the certificate issued for that connection.
The command is also responsible for enabling remote management of sessions, for example by enabling unauthorized session interruption.

- **GSH Agent** (git `agent` folder) is responsible for confirming the mapping performed on the server-side certificate. It runs every time a certificate authentication is performed on the OpenSSH server and queries the GSH API to confirm the operation. In the future, GSH Agent may be responsible for periodically rotating the CA keys on the servers and signing the host keys in order to avoid TOFU problems (running in crontab for example).

## User flow (docker)
[[/images/gsh_docker.gif]]

## User flow (terminal)

1. User runs `gsh host-connect 10.10.10.10` client
2. The client checks to see if an OpenID Connect JWT already exists in credentials manager of the user for current target. If it exists and it is valid, it goes to step 6, if it does not exist or is not valid, it continues in 3
3. The client starts a local web server and redirects the user to the OpenID Connect provider by pointing the local web server as the return URL
4. The user authenticates and the browser redirects the `code` to the client on the local web server
5. The client, with `code`, requests the user's access and refresh token (JWT).
6. The client, with the user's JWT, generates an SSH key pair and sends [a request to the API](https://github.com/globocom/gsh/wiki/routes-post-certificates)
7. The API processes the request, verifying that the user has the appropriate permissions (**TODO**) and generates a certificate for the user 
8. The client, with the SSH certificate and the keys already generated, makes a connection [using SSH on the server](https://github.com/globocom/gsh/wiki/manual-openssh-client)

## User flow (web)

1. User authenticates in web interface at gsh.example.com
2. The gsh.example.com application verifies that the user has a valid session if he does not redirect the user to the OpenID Connect authentication.
3. The user selects the server he would like to have access to and the configuration parameters (access time, remote user, key to be used)
4. The web interface generates a certificate for the user
5. The user uses the certificate to [connect to the server](https://github.com/globocom/gsh/wiki/manual-openssh-client)

## Remote host flow

1. The server receives the connection with the user's certificate
2. The SSH server checks if the certificate is valid and if is signed by [one of the configured CAs] (https://man.openbsd.org/sshd_config#TrustedUserCAKeys)
3. The SSH server checks if the `principal` attribute in the certificate is valid using gsh-agent configured at [AuthorizedPrincipalsCommand](https://man.openbsd.org/sshd_config#AuthorizedPrincipalsCommand)
4. `gsh-agent` receives the parameters of the certificate (`key-id` and `username`) and verifies in the GSH API if that connection should be authorized. If it is not, it blocks the connection, if it does, it returns the [server-expected configuration](http://man.openbsd.org/sshd.8#AUTHORIZED_KEYS_FILE_FORMAT)
5. The SSH server checks whether the certificate has the `force-command` attribute. If it does, it executes `gsh-shell` which makes it possible to audit the commands performed on the accessed host. (**TODO**)