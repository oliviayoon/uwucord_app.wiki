# Backend Routes

## HTML
* `GET /`  `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:userId` - show current user's information
* `POST /api/users` - sign up
* `PATCH /api/users/:userId` - edit an existing user
* `DELETE /api/users/:userID` - delete an existing user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `servers`
* `POST /api/servers` - creates a server
* `GET /api/servers/:serverId` - shows current server's information
* `PATCH /api/servers/:serverId` - edit an existing server
* `DELETE /api/servers/:serverId` - delete an existing server

### `channels`
* `POST /api/channels` - creates a channel
* `GET /api/channels/:channelId` - shows current channel's information
* `GET /api/channels` - shows all channels within a server
* `PATCH /api/channels/:channelId` - edit an existing channel
* `DELETE /api/channels/:channelId` - delete an existing channel

### `messages`
* `POST /api/messages` - creates a new message
* `GET /api/messages` - shows all messages within a channel
* `PATCH /api/messages/:messageId` - edit an existing message
* `DELETE /api/messages/:messageId` - delete an existing message
