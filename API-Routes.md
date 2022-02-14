## API Routes
### `users`
- `GET /api/users/:id` - returns a user's information
- `POST /api/users` - creates a new user
- `POST /api/users/:id/friend` - creates a friend request or accepts an existing friend request
- `DELETE /api/users/:id/friend` - removes an existing friend or pending friend request
- `POST /api/users/session` - log in as a user
- `DELETE /api/users/session` - log out the current user

### `conversations`
- `GET /api/conversations` - returns all private conversations the logged in user is a member of
- `POST /api/conversations` - creates a conversation 
- `PUT /api/conversations/:id` - edits a conversation
- `DELETE /api/conversations/:id` - deletes a conversation

### `servers`
- `GET /api/servers` - returns all servers the logged in user is a member of
- `POST /api/servers` - creates a server
- `PUT /api/servers/:id` - edits a server
- `DELETE /api/servers/:id` - deletes a server
- `GET /api/servers/suggested` - returns suggestions of existing servers to join
### `channels`
- `GET /api/channels/:channel_id/messages` - returns messages of a channel
- `POST /api/channels` - creates a channel
- `PATCH /api/channels/:id` - edits a channel's name
- `DELETE /api/channels/:id` - deletes a channel

### `messages`
- `POST /api/messages` - creates message
- `PATCH /api/messages/:id` - edits a message
- `DELETE /api/messages/:id` - deletes a message

### `memberships`
- `POST /api/memberships` - creates membership to a server
- `DELETE /api/memberships/:id` - deletes membership to a server