
# **`users`**

| column name     | data type | details                     |
|-----------------|-----------|-----------------------------|
| `id`             | integer   | not null, primary key      |
| `username`        | string    | not null, unique, indexed |
| `email`           | string    | not null, unique, indexed |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, unique, indexed |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

# **`questions`**

| column name | data type | details                          |
|-------------|-----------|----------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `body`        | text      | not null                       |
| `reputation`  | integer   | default: 0                     |
| `category_id` | integer   | not null, foreign_key, indexed |
| `author_id`   | integer   | not null, foreign key, indexed |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

`author_id` references `users`

# **`categories`**

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
| `description` | text      | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |


# **`answers`**

| column name | data type | details                       |
|-------------|-----------|-------------------------------|
| `id`          | integer   | not null, primary key         |
| `author_id`   | integer   | not null, foreign key, indexed|
| `question_id` | integer   | not null, foreign key, indexed|
| `reputation`  | integer   | default: 0                     |
| `body`        | text      | not null                      |
| `created_at`  | datetime  | not null                      |
| `updated_at`  | datetime  | not null                      |

joins table with `users`, `questions`

`author_id` references `users`

`question_id` references `questions`

# **`votes`**

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `voter_id`     | integer   | not null, foreign key, indexed |
| `votable_type` | string    | not null, indexed              |
| `votable_id`   | bigint   | not null, foreign key, indexed |
| `status`       | boolean   | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

[`votable_id`, `votable_type`], polymorphic association
`voter_id` references `users` table
`status` [true, false]




