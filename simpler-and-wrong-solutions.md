# Possible solutions that are simpler and wrong

This session presents some possible solutions that could be used as a way to solve the problem that the GSH proposes to solve.

***

> Could I solve the problem by putting public keys in `.ssh/authorized_keys`?

Placing the keys in `.ssh/authorized_keys` has the problem of **managing files on multiple systems**. Each new employee or each employee dismissed would have the problem of having to be inserted or removed from the file (imagining that all users authenticated as `root`).


***

> Could I solve the problem using a directory-based authentication, such as an OpenLDAP?

Using an LDAP service would allow you to authenticate each user specifically (without using a generic user such as `root`). You could also use the LDAP service to store users' keys and have centralized management. The problem with using an LDAP service is that you **would not have control over the authorization**, ie, you can not authorize if a user could authenticate to a system. Using an LDAP service, all shell-based users could authenticate on all systems that are using it.

***



