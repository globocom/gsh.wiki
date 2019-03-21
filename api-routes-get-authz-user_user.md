# GET /authz/user/:user

Returns all registred roles to informed user. This route only can be used by admin users. This users are configured with `GSH_PERM_ADMIN` environment variable.

### Example with `curl`

```
$ curl -v -H "Authorization: JWT ***" localhost:8000/authz/user/admin@example.com | jq .
* TCP_NODELAY set
* Connected to localhost (::1) port 8000 (#0)
> GET /authz/user/admin@example.com HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/7.54.0
> Accept: */*
> Authorization: JWT ***
> 
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Date: Wed, 20 Mar 2019 22:42:43 GMT
< Content-Length: 239
< 
{ [239 bytes data]
100   239  100   239    0     0   8824      0 --:--:-- --:--:-- --:--:--  8851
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