# Permissions

This page explain how Casbin Enforcer is used at GSH API.

At each expression for enforcing, exists two main parts: a `p` part (means a role/**p**olicy part) and a `r` part (means a permission **r**equest part). For example, `p.id` means a Policy ID (stored at database) and `r.id` means a Request ID to be used to verify if user has the corresponding permission. 

The following text explains each of the checks performed when a certificate is requested in the API (using [POST /certificates](https://github.com/globocom/gsh/wiki/api-routes-post-certificates)).

### Checking for `id`

```
(p.id == r.id)
```

This expression only checks whether the ID of the given role matches the ID of the policy being tested.

### Checking for `remoteuser`

```
(p.remoteuser == '*' || ( p.remoteuser == '.' && r.remoteuser == r.currentuser) == true ) || r.remoteuser == p.remoteuser
```

`Remoteuser` is a field used to inform an OpenSSH server which user the certificate holder should impersonate on the remote system. This is very important part of authorization. This expression has 3 parts:
* First part, verifies if the `p.remoteuser` configured in the role has the value `*`. The `*` value means `any remote user`, so an individual with this role can impersonate any user on the remote system (for example, Alice user can login at remote system as Bob, Charlie or root).
* Second part, verifies if `p.remoteuser` configured in the role has the value `.` (dot). The `.` value means `current user`, so an individual with this role can impersonate only your user on the remote system (for example, Alice user only can login at remote systems as Alice).
* Finally, the third part verifies if the `p.remoteuser` configured in the role has same value at request. This means that the individual with this role can only login to the remote system with that user. (for example, Alice can only log in as logviewer).



### Checking for `sourceip` and `targetip`

```
( ipMatch(r.sourceip, p.sourceip) )
```

This expression verifies if `p.sourceip` contains `r.sourceip`. For example, a role with `sourceip` can delimit from which sources the remote system can receive connections (for example, trusted networks or bastion hosts). This verify is a contains type, so if a role is configured with `p.sourceip` equal to` 10.10.10.0/24` and a  certificate request came from IP `10.10.10.1`, this request will be considered authorized, whereas a certificate request came from IP `10.0.0.1` will be considered unauthorized.

The same idea applies to `targetip` verification, but in this case the addresses of remote systems that are validated. In this way, a role can restrict or limit the set of servers that certain users can access.

### Checking for `action`

```
( p.actions == '*' || r.actions == p.actions )
```

`Actions` is a field used to inform an OpenSSH server what permissions the user has when using the certificate. The most common permission is the `permit-pty` but there is a possibility that a certificate has a set of permissions. Currently the GSH API only supports issuing certificates with the `permit-pty` permission.

This expression verifies if the `p.actions` configured in the role has the value `*`. The `*` value means `any action`. Second part, verifies if the `actions` configured in the role has same value at request.