## Postgres Database Schema

### `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, indexed, unique |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

* indexed on `username, unique: true`
* indexed on `session_token, unique: true`

### `servers`

### `channels`

### `messages`



