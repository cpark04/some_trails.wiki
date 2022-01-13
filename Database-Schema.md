### `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `fname`           | string    | not null                  |
| `lname`           | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many reviews`

### `trails`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `trail_name`  | string    | not null, indexed              |
| `description` | string    | not null                       |
| `location`    | string    | not null                       |
| `difficulty`  | string    | not null                       |
| `park_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* index on `trail_name`
* `park_id` references `parks`
* `belongs_to park`
* `has_many reviews`

### `parks`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `park_name`   | string    | not null, indexed     |
| `description` | string    | not null              |
| `location`    | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* index on `park_name`
* `has_many trails`

### `reviews`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `rating`     | integer   | not null                       |
| `comments`   | string    | not null                       |
| `user_id`    | integer   | not null, indexed, foreign key |
| `trail_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `user_id` references `users`
* `trail_id` references `trails`
* `belongs_to user`
* `belongs_to trail`
* index on `user_id`
* index on `trail_id`




