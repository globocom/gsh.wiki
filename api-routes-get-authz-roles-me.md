# GET /authz/roles/me

Returns the current user's roles. To understand more about roles, [read this](https://github.com/globocom/gsh/blob/master/types/roles.go).

### Example using `curl`
```
$ curl -v -H "Authorization: JWT ***" localhost:8000/authz/roles/me | jq .
* TCP_NODELAY set
* Connected to localhost (::1) port 8000 (#0)
> GET /authz/roles/me HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/7.54.0
> Accept: */*
> Authorization: JWT ***
> 
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Date: Wed, 20 Mar 2019 21:21:21 GMT
< Content-Length: 122
< 
{ [122 bytes data]
100   122  100   122    0     0   7632      0 --:--:-- --:--:-- --:--:--  8133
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
    }
  ]
}
```