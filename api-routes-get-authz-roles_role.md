# GET /authz/roles/:role

Returns all registred users associated with a role. This route only can be used by admin users. This users are configured with `GSH_PERM_ADMIN` environment variable.

### Example using `curl`

```
$ curl -v -H "Authorization: JWT ***" http://localhost:8000/authz/roles/teste-cli | jq .
* TCP_NODELAY set
* Connected to localhost (::1) port 8000 (#0)
> GET /authz/roles/teste-cli HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/7.54.0
> Accept: */*
> Authorization: JWT ***
> 
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Date: Mon, 25 Mar 2019 21:12:54 GMT
< Content-Length: 209
< 
{ [209 bytes data]
100   209  100   209    0     0  11777      0 --:--:-- --:--:-- --:--:-- 12294
* Connection #0 to host localhost left intact
{
  "result": "success",
  "role": {
    "id": "teste-cli",
    "remote_user": "*",
    "user_ip": "10.0.0.0/24",
    "remote_host": "10.10.10.0/24",
    "actions": "permit-pty"
  },
  "users": [
    "alice@example.com",
    "bob@example.com"
  ]
}
```