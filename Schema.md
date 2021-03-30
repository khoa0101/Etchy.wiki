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
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null, indexed     |
| `type`          | string        | not null, indexed     |
| `quantity`      | integer       | not null              |
| `user_id`       | integer       | not null, indexed     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
* index on `name`
* index on `type`
* index on `user_id` 
## `cart`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `product_id`    | integer       | not null, indexed     |
| `buyer_id`      | integer       | not null, indexed     |
| `quantity`      | integer       | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
* index on `product_id`
* index on `buyer_id`
## `comments`

## `search`