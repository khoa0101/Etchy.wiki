# Postgres Database Schema
## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
## `products`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `name`          | string        | not null, indexed              |
| `type`          | string        | not null, indexed              |
| `description`   | text          | not null
| `quantity`      | integer       | not null                       |
| `price`         | float         | not null                       |
| `discount`      | float         | not null                       |
| `seller_id`     | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `seller_id` references `users`
* index on `name`
* index on `type`
* index on `seller_id` 
## `carts
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `product_id`    | integer       | not null, indexed, foreign key |
| `buyer_id`      | integer       | not null, indexed, foreign key |
| `quantity`      | integer       | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `product_id` references `products`
* `buyer_id` references `users`
* index on `product_id`
* index on `buyer_id`
## `comments`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null, indexed              |
| `body`          | text          | not null                       |
| `rating`        | integer       | not null, indexed              |
| `product_id`    | integer       | not null, indexed, foreign key |
| `author_id`     | string        | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `author_id` references `users`
* `product_id` references `products` 
* index on `title`
* index on `rating`
* index on `product_id`
* index on `author_id`