# HTML
* `GET /` `StaticPagesController#root`
# API Endpoints
### `users`
* `GET /api/search` - allows for searching for a user
* `GET /api/users/:userId` - returns the user's username and servers of which he/she is a member
* `POST /api/users` - creates a new user
### `session`
* `POST /api/session` - logs in a user
* `DELETE /api/session` - logs out a user
### `servers`
* `GET /api/servers` - returns the servers of which the user is a member
* `POST /api/servers` - creates a new server
* `GET /api/servers/:serverId` - returns server name, owner, channels, and memberships
* `DELETE /api/servers/:serverId` - deletes the server
### `server_memberships`
* `POST /api/server_memberships` - adds a user to a server
* `POST /api/server_memberships` - removes a user from server
### `channels`
* `GET /api/channels` - returns the channels that belong to the server
* `POST /api/channels` - creates a new channel
* `GET /api/channels/:channelId` - returns channel name, owner, and messages
* `DELETE /api/channels/:channelId` - deletes the channel
### `messages`
* `GET /api/messages` - returns the messages that belong to the channel
* `POST /api/messages` - creates a new message
* `GET /api/messages/:messageId` - returns message's body and author
* `PATCH /api/messages/:messageId` - edits the message
* `DELETE /api/messages/:messageId` - deletes the message

