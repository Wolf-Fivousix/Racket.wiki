# HTML
* `GET /` - Landing Page.

# API Endpoints(Backend)
## `Users`
* `POST /api/users` - sign up.

## `Session`
* `POST /api/session` - log in.
* `DELETE /api/session` - log out.

## `Servers`
* `GET /api/servers/:id` - returns a server.
* `POST /api/servers/:id` - create a server.
* `PATCH /api/servers/:id` - update a server.
* `DELETE /api/servers/:id` - delete a server.

## `Server_Members`
* `POST /api/serverMembers` - Add a user to a server.
* `DELETE /api/serverMembers/:id` - Remove a user from a server.

## `Channels`
* `GET /api/channels/:id` - returns a channel.
* `POST /api/channels/:id` - create a channel.
* `PATCH /api/channels/:id` - update a channel.
* `DELETE /api/channels/:id` - delete a channel.

## `Messages`
* `GET /api/messages/:id` - returns a message.
* `POST /api/messages/:id` - create a message.
* `DELETE /api/messages/:id` - delete a message.