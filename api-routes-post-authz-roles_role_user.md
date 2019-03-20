# POST /authz/roles/:role/:user

Associate a role to an user. This route only can be used by admin users. This users are configured with `GSH_PERM_ADMIN` environment variable.

### Example with `curl`

```
$ curl -v -H "Authorization: JWT ***" localhost:8000/authz/roles/admin-supseg/manoel.junior@corp.globo.com -X POST | jq .
* TCP_NODELAY set
* Connected to localhost (::1) port 8000 (#0)
> POST /authz/roles/admin-supseg/manoel.junior@corp.globo.com HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/7.54.0
> Accept: */*
> Authorization: JWT ***
> 
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Date: Wed, 20 Mar 2019 21:09:40 GMT
< Content-Length: 48
< 
{ [48 bytes data]
100    48  100    48    0     0   1634      0 --:--:-- --:--:-- --:--:--  1655
* Connection #0 to host localhost left intact
{
  "message": "Role associated",
  "result": "success"
}
```