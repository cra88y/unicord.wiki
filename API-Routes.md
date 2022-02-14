## API Routes
### `users`
- `GET /api/users/:id` - returns user's information
- `POST /api/users` - creates user
- `POST /api/users/:id/friend` - creates a friend request or accepts an existing friend request
- `DELETE /api/users/:id/friend` - removes an existing friend or pending friend request
- `POST /api/users/session` - log in
- `DELETE /api/users/session` - log out

### `conversations`
- `GET /api/conversations` - returns all private conversations the logged in user is a member of
- `POST /api/conversations` - creates conversation
- `PUT /api/conversations/:id` - edits conversation
- `DELETE /api/conversations/:id` - deletes conversation

### `servers`
- `GET /api/servers` - returns all servers the logged in user is a part of
- `POST /api/servers` - creates server
- `PUT /api/servers/:id` - edits server
- `DELETE /api/servers/:id` - deletes server
- `GET /api/servers/suggested` - returns suggestions of existing servers to join
### `channels`
- `GET /api/channels/:id` - returns channel
- `GET /api/channels/:channel_id/messages` - returns messages
- `POST /api/channels` - creates channel
- `PATCH /api/channels/:id` - edits channel
- `DELETE /api/channels/:id` - deletes channel

### `messages`
- `POST /api/messages` - creates message
- `PATCH /api/messages/:id` - edits message
- `DELETE /api/messages/:id` - deletes message

### `memberships`
- `POST /api/memberships` - creates membership to a server
- `DELETE /api/memberships/:id` - deletes membership to a server