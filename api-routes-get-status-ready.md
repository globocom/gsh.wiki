# GET /status/ready

Returns WORKING when GSH API process is ready to receive connections.

### Example with `curl`

```
$ curl -v localhost:8000/status/ready
* TCP_NODELAY set
* Connected to localhost (::1) port 8000 (#0)
> GET /status/ready HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/7.54.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Content-Type: text/plain; charset=UTF-8
< Date: Wed, 20 Mar 2019 22:23:14 GMT
< Content-Length: 7
< 
* Connection #0 to host localhost left intact
WORKING
```