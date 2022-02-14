## API Routes
### `users`
- `GET /api/users/:id` - returns user's information
- `POST /api/users` - creates user
- `POST /api/users/:id/friend` - creates a friend request or accepts a friend request

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `conversations`
- `GET /api/conversations` - returns all conversations the logged in user is a part of
- `POST /api/conversations` - creates conversation
- `PATCH /api/conversations/:id` - edits conversation
- `DELETE /api/conversations/:id` - deletes conversation

### `servers`
- `GET /api/servers` - returns all servers the logged in user is a part of
- `POST /api/servers` - creates server
- `PUT /api/servers/:id` - edits server
- `DELETE /api/servers/:id` - deletes server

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
- `POST /api/memberships` - creates membership
- `DELETE /api/memberships/:id` - deletes membership