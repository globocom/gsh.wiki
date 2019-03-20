# GET /certificates/:certificate

Returns certificate info (primary used by GSH Agent). The certificate param at query string is certificate serial.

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