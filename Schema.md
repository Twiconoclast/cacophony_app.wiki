## Postgres Database Schema

### `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, indexed, unique |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

* index on `username, unique: true`
* index on `session_token, unique: true`

### `servers`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, indexed, unique      |
| `server_name` | string    | not null, indexed, unique      |
| `owner_id`    | integer   | not null, indexed, foreign key |
| `private`     | boolean   | not null                       |
| `default_channel_id`     | integer   |    foreign key                |
| `recipient_id`     | integer   |         foreign key              |

* `owner_id` references `users`
* index on `[:server_name, :owner_id], unique: true`

### `channels`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`           | integer   | not null, indexed, unique      |
| `channel_name` | string    | not null, indexed, unique      |
| `owner_id`     | integer   | not null, indexed, foreign key |
| `server_id`    | integer   | not null, indexed, foreign key |

* `server_id` references `servers`
* `owner_id` references `users`
* index on `[:channel_name, :server_id], unique: true`

### `messages`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, indexed, unique      |
| `body`        | string    | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `channel_id`  | integer   | not null, indexed, foreign key |

* `author_id` references `users`
* `channel_id` references `channels`
* index on `author_id`
* index on `channel_id`

### `server_memberships`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, indexed, unique      |
| `server_id`   | integer   | not null, indexed, foreign key |
| `member_id`   | integer   | not null, indexed, foreign key |

* `server_id` references `servers`
* `member_id` references `users`
* index on [:server_id, :member_id], unique: true` 

