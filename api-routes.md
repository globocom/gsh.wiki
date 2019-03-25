# API Routes

This page has documentation to interact with GSH API.

***
### Healthcheck and discovery
* [GET /status/live](api-routes-get-status-live): Returns WORKING when GSH API process is UP
* [GET /status/ready](api-routes-get-status-ready): Returns WORKING when GSH API process is ready to receive connections
* [GET /status/config](api-routes-get-status-config): Returns configuration used by GSH CLI and GSH UI.

***
### Certificates
* [POST /certificates](api-routes-post-certificates): Receive a certificate request, generate a certificate and return a JSON with it
* [GET /certificates/:certificate](api-routes-get-certificates_certificate): Returns certificate info (primary used by GSH Agent)
* [GET /publickey](api-routes-get-publickey): Returns public key used by CA

***
### Permissions
* [GET /authz/roles/me](api-routes-get-authz-roles-me): Returns the current user's roles
* [GET /authz/roles](api-routes-get-authz-roles): Returns all registred roles (for admin users)
* [GET /authz/roles/:role](api-routes-get-authz-roles_role): Returns all registred users associated with a role (for admin users)
* [POST /authz/roles](api-routes-post-authz-roles): Create new role (for admin users)
* [DELETE /authz/roles/:role](api-routes-delete-authz-roles_role): Removes a role by id (for admin users)
* [POST /authz/roles/:role/:user](api-routes-post-authz-roles_role_user): Associate a role to an user (for admin users)
* [DELETE /authz/roles/:role/:user](api-routes-delete-authz-roles_role_user): Dissociate a role to an user (for admin users)
* [GET /authz/user/:user](api-routes-get-authz-user_user): Returns all registred roles to informed user (for admin users)