# Schema

## `users`

| column name              | data type  | details     |
|-----------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `email`           | integer  | not null, indexed, unique |
| `subscription`    | string   | not null                  |
| `password_digest` | string   | not null, indexed, unique |
| `session_token`   | string   | not null, indexed, unique |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |