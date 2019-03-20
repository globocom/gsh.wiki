# GET /publickey

Returns public key used by CA. When GSH API do not use external CA, this route returns the value configured at `GSH_CA_PUBLIC_KEY` environment variable.

### Example with `curl`

```
$ curl -v  localhost:8000/publickey | jq .
* TCP_NODELAY set
* Connected to localhost (::1) port 8000 (#0)
> GET /publickey HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/7.54.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Date: Wed, 20 Mar 2019 22:35:12 GMT
< Content-Length: 446
< 
{ [446 bytes data]
100   446  100   446    0     0  12678      0 --:--:-- --:--:-- --:--:-- 12742
* Connection #0 to host localhost left intact
{
  "public_key": "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDDH4i1QKscHWIhmfRBQuMbyBjqLwho/tu3LWFoiw1ZyqcRMvGCtiKIKH6TqGhrsnHNHcGD1MWLikmfa3quADFzOg/RTkohHLUxkvFV3xMX1yuarosJhb5zoTBEfDIfLQIhSjeKoGFB91hOzXpxtedneFuh3qD7DjKYWQSkybKJhBkOM4PGAlHu/aReynBz87LkH2U7dJPgRifsJDGq3CxsW5uMYGLYEyi46YtccYJoLOGFcurp77xYxr66D2DvJ1feAEIZPlkAB5PD2PDV9ng/2biQ4cF8VFGReTzcdSGYgAjjwrGYuq+EjnfBbi2lJs7oSXViXbBLaqfo70sQzdjd manoel.junior@mac301188.local",
  "result": "success"
}
```