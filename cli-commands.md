# CLI commands

The Command Line Interface client for GSH has a subset of commands. This is a reference documentation about all possible commands using CLI client.

##### Table of Contents  
[Managing remote GSH API endpoints](#managing-remote-gsh-api-endpoints)  
[Add a new target `target-add`](#add-a-new-target)  
[List existing targets `target-list`](#list-existing-targets)  
[Define one target as the current `target-set`](#define-one-target-as-the-current)  
[Remove one target `target-remove`](#remove-one-target)  
[Login `login`](#login)  
[Managing roles](#managing-roles)  
[Add a new role `role-add`](#add-a-new-role)  
[List existing roles `role-list`](#list-existing-roles)  
[Remove one role `role-remove`](#remove-one-role)  
[Assign a role to an user `role-assign`](#assign-a-role-to-an-user)  
[Dissociates a role from an user `role-dissociate`](#dissociates-a-role-from-an-user)  
[List users with a role `role-list-users`](#list-users-with-a-role)  
[Connect at host using GSH CLI `host-connnect`](#connect-at-host-using-gsh-cli)  


***
## Managing remote GSH API endpoints

Target is used to manage the address of the remote GSH API. Each target is identified by a label and a HTTP/HTTPS address. The client requires at least one target to connect to, there's no default target. A user may have multiple targets, but only one will be used at a time.

***
### Add a new target

```
$ gsh target-add <label> <target> [--set-current|-s]
```

Adds a new entry to the list of available targets

Flags:

<table>
  <tr>
    <td colspan="2">-s, --set-current</td>
  </tr>
  <tr>
    <td> </td>
    <td>(= false) Add and define the target as the current target</td>
  </tr>
</table>

Minimum # of arguments: 2

#### Example usage
```
$ gsh target-add example https://gsh-api.example.com
Using config file: /Users/manoel.junior/.gshc/config.yaml

New target example -> https://gsh-api.example.com added to target list
```

***
### List existing targets

```
$ gsh target-list
```

Displays the list of targets, marking the current with `*`.

#### Example usage
```
$ gsh target-list
Using config file: /Users/manoel.junior/.gshc/config.yaml

* example (https://gsh-api.example.com)
```

***
### Define one target as the current

```
$ gsh target-set <label>
```

Define one target as the current from list. If there is a target selected as current, it will be deactivated and the target chosen will become current.

#### Example usage
```
$ gsh target-set example
Using config file: /Users/manoel.junior/.gshc/config.yaml

New target is example -> https://gsh-api.example.com
```

***
### Remove one target

```
$ gsh target-remove <label>
```

Removes one target from the list. If the removed target is the current target, no other target is selected as current, so it is necessary to use `target-set` command to define a new current target.

#### Example usage
```
$ gsh target-remove example 
Using config file: /Users/manoel.junior/.gshc/config.yaml

Target example -> https://gsh-api.example.com removed from target list
```

***
## Login

```
$ gsh login
```

Initiates a new gsh session for a user

#### Example usage
```
$ gsh login
Using config file: /Users/manoel.junior/.gshc/config.yaml

Successfully logged in!
```


***
## Managing roles

Roles are used to control how users can use GSH API to issue certificates for them. Roles can control:
* users sources IP allowed to connect at servers with GSH Agent (user-ip)
* destination IP of servers with GSH Agent (remote-host)
* user that be allowed impersonate at servers (remote-user)
* permissions or critical options set at OpenSSH certificate (actions)

***
### Add a new role

```
$ gsh role-add <id or label> [--user-ip|-s] [--remote-host|-d] [--remote-user|-u] [--actions|-a]
```

Adds a new role.

Flags:

<table>
  <tr>
    <td colspan="2">-s, --user-ip</td>
  </tr>
  <tr>
    <td> Required</td>
    <td> Define a network allowed to connect at servers.</td>
  </tr>
  <tr>
    <td colspan="2">-d, --remote-host</td>
  </tr>
  <tr>
    <td> Required</td>
    <td> Define a server network that this role enable access.</td>
  </tr>
  <tr>
    <td colspan="2">-u, --remote-user</td>
  </tr>
  <tr>
    <td> Required</td>
    <td> Define username that will be impersonated by user at the server after login. This param accepts * (any) that means a user defined username. This params accepts . (self) that means same user used at login and this param can accept a fixed string (like 'operator', for example).</td>
  </tr>
  <tr>
    <td colspan="2">-a, --actions</td>
  </tr>
  <tr>
    <td> Required</td>
    <td> (="permit-pty") Defines certificate critical options.</td>
  </tr>
</table>

Minimum # of arguments: 1

#### Example usage
```
$ gsh role-add example -s 10.10.0.0/24 -d 10.10.10.0/24 -u '*' -a permit-pty
Using config file: /Users/manoel.junior/.gshc/config.yaml

Role created
```

***
### List existing roles

```
$ gsh role-list
```

Displays the list of roles. If a user is provided, roles for this user is listed. To list roles for current user, use `gsh role-list-me`.

#### Example usage
```
$ gsh role-list
Using config file: /Users/manoel.junior/.gshc/config.yaml

+------------+-------------+----------------+---------------+------------+
| ID         | Remote user | User IP        | Remote host   | Actions    |
+------------+-------------+----------------+---------------+------------+
| example    | *           | 10.10.0.0/24   | 10.10.10.0/24 | permit-pty |
+------------+-------------+----------------+---------------+------------+
```

Or for a specific user:
```
$ gsh role-list alice@example.com
Using config file: /Users/manoel.junior/.gshc/config.yaml

+----+-------------+---------+-------------+---------+
| ID | Remote user | User IP | Remote host | Actions |
+----+-------------+---------+-------------+---------+
+----+-------------+---------+-------------+---------+
```

***
### Remove one role

```
$ gsh role-remove <id or label>
```

Removes one role from the list.

#### Example usage
```
$ gsh role-remove self-users
Using config file: /Users/manoel.junior/.gshc/config.yaml

Role removed
```

***
### Assign a role to an user

```
$ gsh role-assign <role id> <user>
```

#### Example usage
```
$ gsh role-assign example alice@example.com
Using config file: /Users/manoel.junior/.gshc/config.yaml

Role associated
```

***
### Dissociates a role from an user

```
$ gsh role-dissociate <role id> <user>
```

#### Example usage
```
$ gsh role-dissociate example alice@example.com
Using config file: /Users/manoel.junior/.gshc/config.yaml

Role disassociated
```

***
### List users with a role

```
gsh role-list-users <id or label>
```

List users associated with a role.

```
$ gsh role-list-users example
Using config file: /Users/manoel.junior/.gshc/config.yaml

+---------+-------------+--------------+---------------+------------+---------------------+
| ID      | Remote user | User IP      | Remote host   | Actions    | Users               |
+---------+-------------+--------------+---------------+------------+---------------------+
| example | *           | 10.10.0.0/24 | 10.10.10.0/24 | permit-pty | alice@example.com   |
| example | *           | 10.10.0.0/24 | 10.10.10.0/24 | permit-pty | bob@example.com     |
| example | *           | 10.10.0.0/24 | 10.10.10.0/24 | permit-pty | charlie@example.com |
+---------+-------------+--------------+---------------+------------+---------------------+
```

## Connect at host using GSH CLI

### Host connect

```
$ gsh host-connect|h|c [--dry|-d] [--key-type|-t] [--port|-p] [--source|-s] [--username|-u] <IP>
```

Opens a remote shell inside host, using SSH certificates

Flags:

<table>
  <tr>
    <td colspan="2">-d, --dry</td>
  </tr>
  <tr>
    <td> </td>
    <td>(= false) Does not connect to the remote host using SSH, just prints the command to be executed</td>
  </tr>
  <tr>
    <td colspan="2">-t, --key-type</td>
  </tr>
  <tr>
    <td> </td>
    <td>(= rsa) Defines type of auto generated ssh key pair</td>
  </tr>
  <tr>
    <td colspan="2">-p, --port</td>
  </tr>
  <tr>
    <td> </td>
    <td>(= 22) Defines destination port used to connect remote host</td>
  </tr>
  <tr>
    <td colspan="2">-s, --source</td>
  </tr>
  <tr>
    <td> </td>
    <td>(= local ip address) Defines user IP used as source to remote host</td>
  </tr>
  <tr>
    <td colspan="2">-u, --username</td>
  </tr>
  <tr>
    <td> </td>
    <td>(= from OIDC token) Defines remote user used on remote host</td>
  </tr>
</table>

Minimum # of arguments: 2

#### Example usage
Example with dry flag:
```
$ gsh host-connect -d 10.10.10.1
Using config file: /Users/manoel.junior/.gshc/config.yaml

ssh -i /Users/manoel.junior/.gshc/certs/prod/O5NZnvn47Mq9zfZfDm16nh9GQh1YesEj -i /Users/manoel.junior/.gshc/certs/prod/O5NZnvn47Mq9zfZfDm16nh9GQh1YesEj-cert.pub -l manoel.junior -p 22 10.10.10.1
```

Example without dry flag:
```
$ gsh host-connect 10.10.10.1
Using config file: /Users/manoel.junior/.gshc/config.yaml

Last login: Mon Mar 25 19:54:05 2019
-bash-4.2$
```

Example as root:
```
$ gsh host-connect -u root 10.10.10.1
Using config file: /Users/manoel.junior/.gshc/config.yaml

Last login: Mon Mar 11 18:00:01 2019
[root@example ~]
```