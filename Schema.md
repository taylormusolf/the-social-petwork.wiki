# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `fname`           | string    | not null                  |
| `lname`           | string    | not null                  |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `pets`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `name`            | string    | not null                  |
| `owner_id`        | bigint    | not null, indexed         |
| `species`         | string    | not null                  |         
| `bio`             | string    |                           |
| `birthdate    `   | date      |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `owner_id` references `users`
+ index on `owner_id, unique: true`
+ `has_many posts`
+ `has_many likes`
+ `belongs_to owner`
  
## `posts`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `pets`
+ index on `author_id`
+ `belongs_to author`
  
## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `pet_id`          | bigint    | not null, indexed, foreign key |
| `post_id`         | bigint    | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `pet_id` references `pets`  
+ `post_id` references `posts`
+ index on `[:post_id, :pet_id], unique: true`
+ `belongs_to post`
+ `belongs_to pet`
