# CLI commands

The Command Line Interface client for GSH has a subset of commands. This is a reference documentation about all possible commands using CLI client.

## Managing remote GSH API endpoints

Target is used to manage the address of the remote GSH API. Each target is identified by a label and a HTTP/HTTPS address. The client requires at least one target to connect to, there's no default target. A user may have multiple targets, but only one will be used at a time.

### Add a new target

```
$ gshc target-add <label> <target> [--set-current|-s]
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

### List existing targets

```
$ tsuru target-list
```

Displays the list of targets, marking the current with `*`.

### Define one target as the current

```
$ tsuru target-set <label>
```

Define one target as the current from list. If there is a target selected as current, it will be deactivated and the target chosen will become current.

### Remove one target

```
$ tsuru target-remove <label>
```

Removes one target from the list. If the removed target is the current target, no other target is selected as current, so it is necessary to use `target-set` command to define a new current target.