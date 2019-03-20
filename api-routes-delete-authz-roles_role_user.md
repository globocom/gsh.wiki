# DELETE /authz/roles/:role/:user

Disassociate a role to an user. This route only can be used by admin users. This users are configured with `GSH_PERM_ADMIN` environment variable.

### Example with `curl`

```
$ curl -v -H "Authorization: JWT ***" localhost:8000/authz/roles/admin-test/admin@example.com -X DELETE | jq .
* TCP_NODELAY set
* Connected to localhost (::1) port 8000 (#0)
> DELETE /authz/roles/admin-test/admin@example.com HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/7.54.0
> Accept: */*
> Authorization: JWT ***
> 
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Date: Wed, 20 Mar 2019 22:54:54 GMT
< Content-Length: 51
< 
{ [51 bytes data]
100    51  100    51    0     0   2050      0 --:--:-- --:--:-- --:--:--  2125
* Connection #0 to host localhost left intact
{
  "message": "Role disassociated",
  "result": "success"
}

```
