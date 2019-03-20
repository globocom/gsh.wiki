# DELETE /authz/roles/:role

Removes a role by id. This route only can be used by admin users. This users are configured with `GSH_PERM_ADMIN` environment variable.

### Example with `curl`

```
$ curl -v -H "Authorization: JWT ***" localhost:8000/authz/roles/admin-supseg -X DELETE -H "Content-type: application/json"
* TCP_NODELAY set
* Connected to localhost (::1) port 8000 (#0)
> DELETE /authz/roles/admin-supseg HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/7.54.0
> Accept: */*
> Authorization: JWT ***
> Content-type: application/json
> 
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Date: Wed, 20 Mar 2019 20:59:25 GMT
< Content-Length: 45
< 
* Connection #0 to host localhost left intact
{"message":"Role removed","result":"success"}
```