# GET /certificates/:serial

Returns certificate info (primary used by GSH Agent). The serial param at query string is certificate serial (REQUIRED).

Others params:
- **certificate**: the base64 encoded-certificate (ex: `AAAAAxxas...=`)
- **certificate_type**: the certificate type (ex: `ssh-rsa-cert-v01@openssh.com`)
- **key_id**: the key-id from certificate (ex: `user[jim] from[192.168.2.5] command[] sshKey[80:29:f7:fc:1d:1a:7f:4b:c8:2a:2a:e0:08:e6:d3:32] ca[SHA256:RxYN1gR5ftdfOINbbcT+EYv9BM6AJzrcfz0I0aazESA] valid to[2019-03-20T19:36:39-03:00]` or `vault-approle-fingerprint`)
- **key_fingerprint**: the public key fingerprint used for certificate (ex: `SHA256:AGTHsMpTALvkyaT2A0Fh5VzsyhAZWxgZH3BvXiyEQsI`)



Certificate example (generated with [POST /certificates](https://github.com/globocom/gsh/wiki/api-routes-post-certificates)):
```
$ ssh-keygen -Lf gsh-cert.pem 
gsh-cert.pem:
        Type: ssh-rsa-cert-v01@openssh.com user certificate
        Public key: RSA-CERT SHA256:AGTHsMpTALvkyaT2A0Fh5VzsyhAZWxgZH3BvXiyEQsI
        Signing CA: RSA SHA256:RxYN1gR5ftdfOINbbcT+EYv9BM6AJzrcfz0I0aazESA
        Key ID: "user[jim] from[192.168.2.5] command[] sshKey[80:29:f7:fc:1d:1a:7f:4b:c8:2a:2a:e0:08:e6:d3:32] ca[SHA256:RxYN1gR5ftdfOINbbcT+EYv9BM6AJzrcfz0I0aazESA] valid to[2019-03-20T19:36:39-03:00]"
        Serial: 0
        Valid: from 2019-03-20T19:26:09 to 2019-03-20T19:36:39
        Principals: 
                jim
        Critical Options: 
                source-address 192.168.2.5
        Extensions: 
                permit-pty
```

### Example with `curl`

```
$ curl -v localhost:8000/certificates/0 | jq .
* TCP_NODELAY set
* Connected to localhost (::1) port 8000 (#0)
> GET /certificates/0 HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/7.54.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Date: Wed, 20 Mar 2019 22:31:04 GMT
< Content-Length: 69
< 
{ [69 bytes data]
100    69  100    69    0     0   7912      0 --:--:-- --:--:-- --:--:--  8625
* Connection #0 to host localhost left intact
{
  "remote_host": "192.168.2.105",
  "remote_user": "jim",
  "result": "success"
}
```

### Example with `curl` and `key-id`

```
$ curl -v localhost:8000/certificates/0?key_id=user%5Bjim%5D%20from%5B192.168.2.5%5D%20command%5B%5D%20sshKey%5B80%3A29%3Af7%3Afc%3A1d%3A1a%3A7f%3A4b%3Ac8%3A2a%3A2a%3Ae0%3A08%3Ae6%3Ad3%3A32%5D%20ca%5BSHA256%3ARxYN1gR5ftdfOINbbcT%2BEYv9BM6AJzrcfz0I0aazESA%5D%20valid%20to%5B2019-03-20T19%3A36%3A39-03%3A00%5D
* TCP_NODELAY set
* Connected to localhost (::1) port 8000 (#0)
> GET /certificates/0?key_id=user%5Bjim%5D%20from%5B192.168.2.5%5D%20command%5B%5D%20sshKey%5B80%3A29%3Af7%3Afc%3A1d%3A1a%3A7f%3A4b%3Ac8%3A2a%3A2a%3Ae0%3A08%3Ae6%3Ad3%3A32%5D%20ca%5BSHA256%3ARxYN1gR5ftdfOINbbcT%2BEYv9BM6AJzrcfz0I0aazESA%5D%20valid%20to%5B2019-03-20T19%3A36%3A39-03%3A00%5D HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/7.54.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Date: Tue, 18 Jun 2019 16:59:18 GMT
< Content-Length: 79
< 
{
  "remote_host": "192.168.2.105",
  "remote_user": "jim",
  "result": "success"
}
```