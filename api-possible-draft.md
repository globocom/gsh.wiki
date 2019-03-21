# Possible API Draft

The purpose of this document is to design the possible API routes and its functionalities.

### Certificates
- **POST /certificates**: generates a certificate for user access host
- **GET  /certificates/:cert/sessions**: gets the sessions that used a given certificate

### Users
- **GET  /users/:email/sessions**: Gets a user's sessions
- **GET  /users/:email/certificates**: Gets a user's certificates

### Sessions
- **GET /sessions**: Gets all sessions
- **GET /sessions/:session/commands**: gets the commands executed in a given session

### Hosts
- **GET /hosts/:ip/sessions**: gets the sessions in a given host

### Realms
- **GET /realm/:realm/configuration**: gets the realm configuration
- **GET /realm/:realm/permissions**: gets the realm permissions