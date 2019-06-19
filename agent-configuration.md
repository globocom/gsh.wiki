# Agent configuration

## GSH agent specific configuration


## SSH Server configuration

The sshd config must be changed in order to run gsh-agent on every authentication, this is accomplished adding the three following directives to the `sshd_config`:

```
TrustedUserCAKeys /etc/ssh/cas.pub
AuthorizedPrincipalsCommand /usr/local/bin/gsh-agent check-permission --serial-number %s --username %u --api https://gsh-api.example.com --key-id %i --key-fingerprint %f --certificate %k --certificate-type %t
AuthorizedPrincipalsCommandUser root
```

* **TrustedUserCAKeys**: is file with CA Public key thats sshd should trust. It can have multiple values, one CA per line.
* **AuthorizedPrincipalsCommand**: is how command sshd will run when a user is trying to authenticate using ssh-certificate. 
The arguments are:
  * **--key-id** `%i`: is the `key-id` of the certificate used for authentication (OPTIONAL).
  * **--key-fingerprint** `%f`: is the public key fingerprint used at certificate (OPTIONAL).
  * **--certificate** `%k`: is the certificate (OPTIONAL).
  * **--certificate-type** `%t`: is the certificate type (OPTIONAL).
  * **--serial-number** `%s`: is the `serial-number` of the certificate (REQUIRED).
  * **--username** `%u`: is the `principals` of the certificate used for authentication (REQUIRED).
  * **--api**: is the GSH API endpoint (ex: https://gsh-api.example.com) (REQUIRED).

  More arguments that can be passed from sshd to the command can be found [here](https://man.openbsd.org/sshd_config#TOKENS).
* **AuthorizedPrincipalsCommandUser**: is which user will run the command defined in `AuthorizedPrincipalsCommand`


