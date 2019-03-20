# GET /status/config

Returns configuration used by [GSH CLI](https://github.com/globocom/gsh/blob/master/cli/cmd/login.go#L130) and GSH UI.

### Example with `curl`

```
$ curl -v localhost:8000/status/config | jq .
* TCP_NODELAY set
* Connected to localhost (::1) port 8000 (#0)
> GET /status/config HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/7.54.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Date: Wed, 20 Mar 2019 22:24:46 GMT
< Content-Length: 94
< 
{ [94 bytes data]
100    94  100    94    0     0  15766      0 --:--:-- --:--:-- --:--:-- 18800
* Connection #0 to host localhost left intact
{
  "oidc_audience": "gsh",
  "oidc_base_url": "http://localhost:8080/auth/realms",
  "oidc_realm": "gsh"
}
```