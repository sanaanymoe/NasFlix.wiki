## **`users`**

| **column name**   | **data type** | **details**             |
|---                |---            |---                      |
|  `id`             | integer       | not null, primary key   |
|  `username`       | string        | not null, index, unique |
|  `email`          | string        | not null, index, unique |
|  `password_digest`| string        | not null                |
|  `session_token`  | string        | not null, index, unique |
|  `created_at`     | datetime      | not null                |
|  `updated_at`     | datetime      | not null                |

* index on `username, unique: true `
* index on `email, unique: true `
* index on `session_token, unique: true `

## **`profiles`**

| **column name**   | **data type**  | **details**             |
|---                |---             |---                      |
|  `id`             | integer        | not null, primary key   |
|  `title`          | string         | not null, index, unique |
|  `user_id`        | string         | not null, index, unique |
|  `created_at`     | datetime       | not null                |
|  `updated_at`     | datetime       | not null                |

* `user_id` references `users`
* index on `user_id`



