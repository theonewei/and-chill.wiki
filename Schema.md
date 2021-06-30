# Schema

## `users`
***

| column name              | data type  | details     |
|-----------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `email`           | integer  | not null, indexed, unique |
| `subscription`    | string   | not null                  |
| `password_digest` | string   | not null, indexed, unique |
| `session_token`   | string   | not null, indexed, unique |
| `image_url`   | string   |  |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |

* index on `email, unique: true`
* index on `password_digest, unique: true`
* index on `session_token, unique: true`

## `profiles`
| column name              | data type  | details     |
|-----------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `name`    | string   | not null                  |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

* index on `name, unique: true`

## `media`
***

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `name`      | string    | not null, indexed, unique |
| `type`        | string    | not null                  |
| `genre`       | string    | not null                  |
| `info`        | text      | not null                  |
| `views`       | integer   | not null                  |
| `image_url`       | string   | not null                  |
| `video_url`       | string   | not null                  |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

* index on `name, unique: true`

## `playback_locations`
***
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `profile_id`          | integer   | not null, indexed, foreign key |
| `media_id`         | integer   | not null, indexed, foreign key |
| `current_location` | integer   |                                |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

* `user_id` references `users`
* `media_id` references `media`
* index on `[:user_id, :media_id], unique: true`

## `lists`
***
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `user_id`          | integer   | not null, indexed, foreign key |
| `media_id`         | integer   | not null, indexed, foreign key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

* `user_id` references `users`
* `media_id` references `media`
* index on `[:user_id, :media_id], unique: true`

## `user_profiles`
***
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `user_id`          | integer   | not null, indexed, foreign key |
| `profile_id`         | integer   | not null, indexed, foreign key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

* `user_id` references `users`
* `profile_id` references `profiles`
* index on `[:user_id, :profile_id], unique: true`