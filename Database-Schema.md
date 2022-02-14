### `users`
|Column Name|Data Type|Details|
|---|---|---|
|**`id`** |  integer | not null, primary key  |
|**`username`** |  string | not null, unique  |
|**`email`** | string | not null, unique |
|**`hashed_password`** | string | not null |
| **`created_at`** | datetime | not null |
| **`updated_at`** | datetime | not null |

### `friendships`
|Column Name|Data Type|Details|
|---|---|---|
| **`id`** | integer | not null, primary key |
| **`user1_id`** | integer | not null, indexed, foreign key |
| **`user2_id`** | integer | not null, indexed, foreign key |
| **`status`** | integer | not null |
| **`created_at`** | datetime | not null |
| **`updated_at`** | datetime | not null |
- `user1_id` and `user2_id` reference `users` table

### `conversations`
|Column Name|Data Type|Details|
|---|---|---|
| **`id`** | integer | not null, primary key |
| **`name`** | string |  |
| **`created_at`** | datetime | not null |
| **`updated_at`** | datetime | not null |

### `servers`
|Column Name|Data Type|Details|
|---|---|---|
| **`id`** | integer | not null, primary key |
| **`owner_id`** | integer | not null, indexed, foreign key |
| **`name`** | string | not null, indexed |
| **`created_at`** | datetime | not null |
| **`updated_at`** | datetime | not null |
- `owner_id` references `users` table

### `channels`
|Column Name|Data Type|Details|
|---|---|---|
| **`id`** | integer | not null, primary key |
| **`server_id`** | integer | not null, foreign key |
| **`name`** | string | not null |
| **`created_at`** | datetime | not null |
| **`updated_at`** | datetime | not null |
- `server_id` references `servers` table

### `memberships`
|Column Name|Data Type|Details|
|---|---|---|
| **`id`** | integer | not null, primary key |
| **`user_id`** | integer | not null, foreign key |
| **`chat_type`** | string | not null|
| **`chat_id`** | integer | not null, foreign key |
| **`created_at`** | datetime | not null |
| **`updated_at`** | datetime | not null |

- `chat_type` is servers and private conversations
- `chat_id` references `servers` or `conversations` tables
- `user_id` references `users` table

### `messages`
|Column Name|Data Type|Details|
|---|---|---|
| **`id`** | integer | not null, primary key |
| **`user_id`** | integer  | not null, indexed, foreign key |
| **`body`** | text | not null |
| **`chat_type`** | string | not null, indexed |
| **`chat_id`** | integer | not null, indexed, foreign key |
| **`created_at`** | datetime | not null |
| **`updated_at`** | datetime | not null |

- `chat_type` is channels and private conversations  
- `chat_id` references `channels` or `conversations` tables
- `user_id` references `users` table