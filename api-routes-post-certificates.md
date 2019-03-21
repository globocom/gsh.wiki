# POST /certificates

This route receives a certificate request with a public key from a user and returns a JSON with a valid certificate with the attributes sent.

This route requires the user to have permissions related to the attributes of his request. A page explaining how permissions work is [available here](https://github.com/globocom/gsh/wiki/api-permissions) and the route for [adding roles](https://github.com/globocom/gsh/wiki/api-routes-post-authz-roles) and [associating roles with users](https://github.com/globocom/gsh/wiki/api-routes-post-authz-roles_role_user) as well.

Attributes:
- **key**: key that will be used in connection in the OpenSSH format
- **remote_user**: user that will be used inside the remote system
- **remote_host**: IP address of the system to be accessed
- **user_ip**: IP address where the user will access

A certificate request is a JSON struct with follow fields:
```
{
    "key":"ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC1sB8sL1RATWY04/aLHlRiIyBc59h+Vr+kcK/RL6yYcT3PqAvzTHMlstXKbG9g4P18+DriHbOxeXQXRL/FZAJTE/kBs4iW/C75gxfny4scEq3xyAepk8R+812UKBN9QDivU7+LJ67YrmrZo8OmfhhVhqqvH8wIrjc85WuEpmqK7FcMZblcS4SgDMuOr11PWx36VNd5XRnRM0gfp3WFh3SRVqKHoH/39VHPHMz7LHt360EwKu9yslV7J0Jj631tG3p3061Nit/VOed6vRdFSE3na5FIwDw+LNvFJR8ahmAUKk1aMllBcRH8oXksDw5YufB84CRIr0znO/+8SIgcKXLl manoel.junior@twofish.local",
    "remote_user":"jim",
    "remote_host":"192.168.2.105",
    "user_ip":"192.168.2.5"
}
```

## Example with `curl`

```
$ curl -v -H "Authorization: JWT ***" localhost:8000/certificates -d @gsh-cert.json -H "Content-type: application/json" | jq .
* TCP_NODELAY set
* Connected to localhost (::1) port 8000 (#0)
> POST /certificates HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/7.54.0
> Accept: */*
> Authorization: JWT ***
> Content-type: application/json
> Content-Length: 508
> 
} [508 bytes data]
* upload completely sent off: 508 out of 508 bytes
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Date: Wed, 20 Mar 2019 22:26:39 GMT
< Content-Length: 1652
< 
{ [1652 bytes data]
100  2160  100  1652  100   508  25061   7706 --:--:-- --:--:-- --:--:-- 25415
* Connection #0 to host localhost left intact
{
  "certificate": "ssh-rsa-cert-v01@openssh.com AAAAHHNzaC1yc2EtY2VydC12MDFAb3BlbnNzaC5jb20AAAAgbR95jAgWRT7G8m/PGdPF2p0Mmm27YwUPFW4IAkovKk0AAAADAQABAAABAQC1sB8sL1RATWY04/aLHlRiIyBc59h+Vr+kcK/RL6yYcT3PqAvzTHMlstXKbG9g4P18+DriHbOxeXQXRL/FZAJTE/kBs4iW/C75gxfny4scEq3xyAepk8R+812UKBN9QDivU7+LJ67YrmrZo8OmfhhVhqqvH8wIrjc85WuEpmqK7FcMZblcS4SgDMuOr11PWx36VNd5XRnRM0gfp3WFh3SRVqKHoH/39VHPHMz7LHt360EwKu9yslV7J0Jj631tG3p3061Nit/VOed6vRdFSE3na5FIwDw+LNvFJR8ahmAUKk1aMllBcRH8oXksDw5YufB84CRIr0znO/+8SIgcKXLlAAAAAAAAAAAAAAABAAAAuHVzZXJbamltXSBmcm9tWzE5Mi4xNjguMi41XSBjb21tYW5kW10gc3NoS2V5WzgwOjI5OmY3OmZjOjFkOjFhOjdmOjRiOmM4OjJhOjJhOmUwOjA4OmU2OmQzOjMyXSBjYVtTSEEyNTY6UnhZTjFnUjVmdGRmT0lOYmJjVCtFWXY5Qk02QUp6cmNmejBJMGFhekVTQV0gdmFsaWQgdG9bMjAxOS0wMy0yMFQxOTozNjozOS0wMzowMF0AAAAHAAAAA2ppbQAAAABckr4BAAAAAFySwHcAAAAlAAAADnNvdXJjZS1hZGRyZXNzAAAADwAAAAsxOTIuMTY4LjIuNQAAABIAAAAKcGVybWl0LXB0eQAAAAAAAAAAAAABFwAAAAdzc2gtcnNhAAAAAwEAAQAAAQEAwx+ItUCrHB1iIZn0QULjG8gY6i8IaP7bty1haIsNWcqnETLxgrYiiCh+k6hoa7JxzR3Bg9TFi4pJn2t6rgAxczoP0U5KIRy1MZLxVd8TF9crmq6LCYW+c6EwRHwyHy0CIUo3iqBhQfdYTs16cbXnZ3hbod6g+w4ymFkEpMmyiYQZDjODxgJR7v2kXspwc/Oy5B9lO3ST4EYn7CQxqtwsbFubjGBi2BMouOmLXHGCaCzhhXLq6e+8WMa+ug9g7ydX3gBCGT5ZAAeTw9jw1fZ4P9m4kOHBfFRRkXk83HUhmIAI48KxmLqvhI53wW4tpSbO6El1Yl2wS2qn6O9LEM3Y3QAAAQ8AAAAHc3NoLXJzYQAAAQB0qQdzqRCIExRQhHI/PgV91PpCTmd91TAo4bs/fKXSYrMX+d9vW/VFLlXWzwK6Z1B8564aOVSi3Rma1FWYpnmi4lGKCswa1fLqLI55iwlNKUTYtC4q1oX7cFbIAnt7rEnhxDBWQcn9WselERpxVQeloU64igKP9fGKb10hzVYecHUvYkyUcZPJBwr7YoAzIihfzE+IYLqAmkGXxuUBTqJ0e1Iirn9IGZG6GRGqJNi383ukevT+5x2h8wuxNzpvYCoKXVyQhlFnMDWTu0/G1QHzUZWgGQzq2BnaeWs8uuYMCAel2NZnoMIqy5VldSDALQfBBKosicEE1/kGpwraC/yZ\n",
  "result": "success"
}
```