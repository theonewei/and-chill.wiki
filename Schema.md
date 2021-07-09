# Schema

## `users`
***

| column name              | data type  | details     |
|-----------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `email`           | integer  | not null, indexed, unique |
| `password_digest` | string   | not null |
| `session_token`   | string   | not null, indexed, unique |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |

* index on `email, unique: true`
* index on `password_digest, unique: true`
* index on `session_token, unique: true`

## `profiles`
| column name              | data type  | details     |
|-----------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `user_id`          | integer   | not null, indexed, foreign key |
| `name`    | string   | not null                  |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

* index on `name`
* index on `user_id`

## `videos`
***

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `name`      | string    | not null, indexed, unique |
| `type`        | string    | not null                  |
| `genre_id`       | string    | not null,foreign key, indexed                  |
| `info`        | text      | not null                  |
| `views`       | integer   | not null                  |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

* index on `name, unique: true`
* index on `genre`
* `genre_id` references `genres`

## `playback_locations`
***
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `profile_id`          | integer   | not null, indexed, foreign key |
| `video_id`         | integer   | not null, indexed, foreign key |
| `current_location` | integer   |                                |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

* `user_id` references `users`
* `video_id` references `video`
* index on `[:user_id, :video_id], unique: true`

## `lists`
***
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `profile_id`          | integer   | not null, indexed, foreign key |
| `video_id`         | integer   | not null, indexed, foreign key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

* `profile_id` references `profiles`
* `video_id` references `videos`
* index on `[:user_id, :video_id], unique: true`

## `genres`
***
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `name`|string|not null, indexed, unique
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

* index on `name, unique: true` 