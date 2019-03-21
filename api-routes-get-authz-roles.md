# GET /authz/roles

Returns all registred roles at API. This route only can be used by admin users. This users are configured with `GSH_PERM_ADMIN` environment variable.

### Example using `curl`

```
$ curl -v -H "Authorization: JWT ***" localhost:8000/authz/roles | jq .
* TCP_NODELAY set
* Connected to localhost (::1) port 8000 (#0)
> GET /authz/roles HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/7.54.0
> Accept: */*
> Authorization: JWT ***
> 
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Date: Wed, 20 Mar 2019 21:21:32 GMT
< Content-Length: 239
< 
{ [239 bytes data]
100   239  100   239    0     0  11038      0 --:--:-- --:--:-- --:--:-- 11380
* Connection #0 to host localhost left intact
{
  "result": "success",
  "roles": [
    {
      "id": "admin",
      "remote_user": "*",
      "user_ip": "0.0.0.0/0",
      "remote_host": "0.0.0.0/0",
      "actions": "*"
    },
    {
      "id": "admin-test",
      "remote_user": "root",
      "user_ip": "10.0.0.0/24",
      "remote_host": "10.0.0.0/8",
      "actions": "permit-pty"
    }
  ]
}
```