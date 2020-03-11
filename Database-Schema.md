
### **`users`**

| column name     | data type | details                     |
|-----------------|-----------|-----------------------------|
| `id`             | integer   | not null, primary key      |
| `username`        | string    | not null, unique, indexed |
| `email`           | string    | not null, unique, indexed |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, unique, indexed |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

### **`questions`**

| column name | data type | details                          |
|-------------|-----------|----------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `body`        | text      | not null                       |
| `author_id`   | integer   | not null, foreign_key, indexed |
| `views`       | integer   | default: 0                               |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

`author_id` references `users`

### **`tags`**

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

### **`taggings`**

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `question_id` | integer   | foreign key, not null, indexed    |
| `tag_id`      | integer   | foreign key, not null, indexed    |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

`question_id` references `questions`

`tag_id` references `tags`

### **`answers`**

| column name | data type | details                       |
|-------------|-----------|-------------------------------|
| `id`          | integer   | not null, primary key         |
| `author_id`   | integer   | not null, foreign key, indexed|
| `question_id` | integer   | not null, foreign key, indexed|
| `body`        | text      | not null                      |
| `created_at`  | datetime  | not null                      |
| `updated_at`  | datetime  | not null                      |

joins table with `users`, `questions`

`author_id` references `users`

`question_id` references `questions`

### **`votes`**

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




