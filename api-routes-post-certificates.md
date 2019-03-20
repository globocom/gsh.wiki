# POST /certificates

This route receives a public key from a user and returns a valid certificate with the attributes sent.

Attributes:
- **key**: key that will be used in connection in the OpenSSH format
- **remote_user**: user that will be used inside the remote system
- **remote_host**: IP address of the system to be accessed
- **user_ip**: IP address where the user will access

## CURL example

### Request
```
curl -v -H "Content-type: application/json" -o id_rsa-cert.pub -d '
{
    "key":"ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC1sB8sL1RATWY04/aLHlRiIyBc59h+Vr+kcK/RL6yYcT3PqAvzTHMlstXKbG9g4P18+DriHbOxeXQXRL/FZAJTE/kBs4iW/C75gxfny4scEq3xyAepk8R+812UKBN9QDivU7+LJ67YrmrZo8OmfhhVhqqvH8wIrjc85WuEpmqK7FcMZblcS4SgDMuOr11PWx36VNd5XRnRM0gfp3WFh3SRVqKHoH/39VHPHMz7LHt360EwKu9yslV7J0Jj631tG3p3061Nit/VOed6vRdFSE3na5FIwDw+LNvFJR8ahmAUKk1aMllBcRH8oXksDw5YufB84CRIr0znO/+8SIgcKXLl manoel.junior@twofish.local",
    "remote_user":"jim",
    "remote_host":"192.168.2.105",
    "user_ip":"192.168.2.5"
} http://GSH_API/certificates  `
```
### Response

```
< HTTP/1.1 200 OK
< Content-Type: text/plain; charset=UTF-8
< Date: Sun, 06 Jan 2019 17:23:01 GMT
< Content-Length: 1642
< 
ssh-rsa-cert-v01@openssh.com AAAAHHNzaC1yc2EtY2VydC12MDFAb3BlbnNzaC5jb20AAAAgODTly4K0jJlNLyKhH7MCOuJtyIRf9NfUlRIekAzZLNUAAAADAQABAAABAQC1sB8sL1RATWY04/aLHlRiIyBc59h+Vr+kcK/RL6yYcT3PqAvzTHMlstXKbG9g4P18+DriHbOxeXQXRL/FZAJTE/kBs4iW/C75gxfny4scEq3xyAepk8R+812UKBN9QDivU7+LJ67YrmrZo8OmfhhVhqqvH8wIrjc85WuEpmqK7FcMZblcS4SgDMuOr11PWx36VNd5XRnRM0gfp3WFh3SRVqKHoH/39VHPHMz7LHt360EwKu9yslV7J0Jj631tG3p3061Nit/VOed6vRdFSE3na5FIwDw+LNvFJR8ahmAUKk1aMllBcRH8oXksDw5YufB84CRIr0znO/+8SIgcKXLlAAAAAAAAAAAAAAABAAAAuHVzZXJbamltXSBmcm9tWzE5Mi4xNjguMi41XSBjb21tYW5kW10gc3NoS2V5WzgwOjI5OmY3OmZjOjFkOjFhOjdmOjRiOmM4OjJhOjJhOmUwOjA4OmU2OmQzOjMyXSBjYVtTSEEyNTY6OU5zLzdHamwxVVFReXBodElLREdZZCtPeUJkVjVrWnNRK3lmaVhzdDg0Y10gdmFsaWQgdG9bMjAxOS0wMS0wNlQxNTozMzowMS0wMjowMF0AAAAHAAAAA2ppbQAAAABcMjlXAAAAAFwyO80AAAA6AAAADWZvcmNlLWNvbW1hbmQAAAAAAAAADnNvdXJjZS1hZGRyZXNzAAAADwAAAAsxOTIuMTY4LjIuNQAAABIAAAAKcGVybWl0LXB0eQAAAAAAAAAAAAABFQAAAAdzc2gtcnNhAAAAASMAAAEBAPj/vg/zXKNBy+GjtW0dZfZ2LQUeCA5FhOiQPaCpKpLO7YMAA63Lb3KbGdDOAnTFS3K69dwA+oItlSO7aEkIfo7YNxCNb6tMIwoa6y3E1hdQI2N+lAhcg2lSQtbeKzpds7vvQ/j5UuSVWvRxBJZOCkXEHRaA7y8e2jWVHQg9kcDeTFCvcIj7AEkBPTUXQFJd/RxDWmiYPSdQ9FTq39y11jKk9YXsG2fjiZo1uenoWCBJi2DJ9gkE53ednJzGAKa7y2+KMHwbPhcuTm19YvtH31M9iF2JtkZx5qXXeWlJ7HgkcY60j2bUfqBIlZH/dor4t6BHcBOAHbm32C4Xe4jSRVMAAAEPAAAAB3NzaC1yc2EAAAEAftdd20Ng4UUU4Id7IHLxjYjrZMPcyyL+0HA+RpQ286+NiUzZN9gc4heRSFfP3BeVh5FksstwaktwtMNslC8YIRWuh2S9fuVSWiUP0gedYUnC/QN3J29VbKV3KeJoswGwb0mkNlKUrxKgZTI+4m93rLPzptJvyQw4n4xfEJQ8xw0kgkb5pgRpmc6Lvx64ZfidZr7heITkYNjuwxpCquLkHsEl2GyGgVpTb53a3IXr6ib8n7I9HOiuOn/wSXvirnDwA6aeJ0fO6+uNah96FW3fE1a8K4l2YYScbD/JX0glbl62GHTT39BHIV8MqLFdKgJMOVSo9C2ZxrUKnNhwpV2ZUA==
```