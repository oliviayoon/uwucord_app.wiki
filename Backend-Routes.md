# Backend Routes

## HTML
* `GET /`  `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:user_id` - show current user's information
* `POST /api/users` - sign up
* `PATCH /api/users/:user_id` - edit an existing user
* `DELETE /api/users/:user_id` - delete an existing user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `servers`
* `POST /api/servers` - creates a server
* `GET /api/servers/:server_id` - shows current server's information
* `PATCH /api/servers/:server_id` - edit an existing server
* `DELETE /api/servers/:server_id` - delete an existing server

### `channels`
* `POST /api/channels` - creates a channel
* `GET /api/channels/:channel_id` - shows current channel's information
* `GET /api/channels` - shows all channels within a server
* `DELETE /api/channels/:channel_id` - delete an existing channel

### `messages`
* `POST /api/messages` - creates a new message
* `GET /api/messages` - shows all messages within a channel
* `PATCH /api/messages/:message_id` - edit an existing message
* `DELETE /api/messages/:message_id` - delete an existing message
