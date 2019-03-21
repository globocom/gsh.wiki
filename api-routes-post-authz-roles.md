# POST /authz/roles

Create new role. This route only can be used by admin users. This users are configured with `GSH_PERM_ADMIN` environment variable.

A role is a JSON struct with follow fields:

```
{
    "id": "admin-test",
    "remote_user": "root",
    "user_ip": "10.0.0.0/24",
    "remote_host": "10.0.0.0/8",
    "actions": "permit-pty"
}
```

### Example with `curl`

```
$ curl -v -H "Authorization: JWT ***" localhost:8000/authz/roles -d @role.json -H "Content-type: application/json"
* TCP_NODELAY set
* Connected to localhost (::1) port 8000 (#0)
> POST /authz/roles HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/7.54.0
> Accept: */*
> Authorization: JWT ***
> Content-type: application/json
> Content-Length: 162
> 
* upload completely sent off: 162 out of 162 bytes
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Date: Wed, 20 Mar 2019 21:21:27 GMT
< Content-Length: 45
< 
* Connection #0 to host localhost left intact
{"message":"Role created","result":"success"}
```