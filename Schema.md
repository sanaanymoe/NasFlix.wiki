## `users`

| **column name**   | **data type** | **details**               |
|---                |---            |---                        |
|  `id`             | integer       | not null, primary key     |
|  `username`       | string        | not null, indexed, unique |
|  `email`          | string        | not null, indexed, unique |
|  `password_digest`| string        | not null                  |
|  `session_token`  | string        | not null, indexed, unique |
|  `created_at`     | datetime      | not null                  |
|  `updated_at`     | datetime      | not null                  |

* index on `username, unique: true `
* index on `email, unique: true `
* index on `session_token, unique: true `

## `profiles`

| **column name**   | **data type**  | **details**               |
|---                |---             |---                        |
|  `id`             | integer        | not null, primary key     |
|  `title`          | string         | not null, indexed, unique |
|  `user_id`        | string         | not null, indexed, unique |
|  `created_at`     | datetime       | not null                  |
|  `updated_at`     | datetime       | not null                  |

* `user_id` references `users`
* index on `user_id`

## `videos`

| **column name**   | **data type**  | **details**                    |
|---                |---             |---                             |
|  `id`             | integer        | not null, primary key          |
|  `title`          | string         | not null, indexed              |
|  `description`    | string         | not null              |
|  `type `          | string         | not null, indexed              |
|  `year`           | integer        | not null                       |
|  `rating`         | integer        | not null                       |
|  `length`         | integer        | not null                       |
|  `director_id`    | integer        | not null, indexed, foreign_key |
|  `created_at`     | datetime       | not null                       |
|  `updated_at`     | datetime       | not null                       |
   
* `director_id` references `actors`
* indexed on `title`
* indexed on `directo_id`
* indexed on `type`
* `type` can either be a `movie` or an `episode` in a show

## `lists`

| **column name**   | **data type**  | **details**                    |
|---                |---             |---                             |
|  `id`             | integer        | not null, primary key          |
|  `profile_id`     | integer        | not null, indexed, foreign_key |
|  `video_id`       | integer        | not null, indexed, foreign_key |
|  `created_at`     | datetime       | not null                       |
|  `updated_at`     | datetime       | not null                       |

* `video_id` references `videos`
* `profile_id` references `profiles`
* indexed on `profile_id`
* indexed on `video_id`

## `actors`

| **column name**   | **data type**  | **details**               |
|---                |---             |---                        |
|  `id`             | integer        | not null, primary key     |
|  `name`           | string         | not null, indexed         |
|  `created_at`     | datetime       | not null                  |
|  `updated_at`     | datetime       | not null                  |

* indexed on `name`

## `castings`

| **column name**   | **data type**  | **details**                    |
|---                |---             |---                             |
|  `id`             | integer        | not null, primary key          |
|  `actor_id`       | string         | not null, indexed, foreign_key |
|  `video_id`       | string         | not null, indexed, foreign_key |
|  `ord`             | integer        | not null                      |
|  `created_at`     | datetime       | not null                       |
|  `updated_at`     | datetime       | not null                       |

* `actor_id` references `actors`
* `video_id` references `videos`
* indexed on `actor_id`
* indexed on `video_id`

## `genres`

| **column name**   | **data type**  | **details**                    |
|---                |---             |---                             |
|  `id`             | integer        | not null, primary key          |
|  `name`           | string         | not null, indexed              |
|  `video_id`       | integer        | not null, foreign_key          |
|  `created_at`     | datetime       | not null                       |
|  `updated_at`     | datetime       | not null                       |

* indexed on `name`
* `video_id` references `videos`