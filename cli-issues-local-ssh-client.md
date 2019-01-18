# Issues with local ssh clients

Some openssh client versions as a BUG related with cert signature algorithm (https://www.spinics.net/lists/openssh-unix-dev/msg05362.html) on version  `OpenSSH_7.8p1, LibreSSL 2.6.2`.

```
debug1: SSH2_MSG_EXT_INFO received
debug1: kex_input_ext_info: server-sig-algs=<rsa-sha2-256,rsa-sha2-512>
debug2: service_accept: ssh-userauth
debug1: SSH2_MSG_SERVICE_ACCEPT received
debug1: Authentications that can continue: publickey,gssapi-keyex,gssapi-with-mic,password
debug1: Next authentication method: publickey
debug1: Offering public key: RSA SHA256:4qJF19CoDM1Deb6afJG7KQTCpbzlpJU7KlehFkcVsxs /Users/manoel.junior/.ssh/id_rsa
debug2: we sent a publickey packet, wait for reply
debug1: Authentications that can continue: publickey,gssapi-keyex,gssapi-with-mic,password
debug1: Offering public key: RSA-CERT SHA256:4qJF19CoDM1Deb6afJG7KQTCpbzlpJU7KlehFkcVsxs /Users/manoel.junior/Downloads/ssh-cert.pub
debug1: send_pubkey_test: no mutual signature algorithm
debug2: we did not send a packet, disable method
debug1: Next authentication method: password
```
