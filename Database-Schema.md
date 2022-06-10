# PostgreSQL Database Schema:
****
## `users`
| column name       | data type| constraint                |
|-------------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `email`           | string   | not null, indexed, unique |
| `username`        | string   | not null, indexed, unique |
| `password_digest` | string   | not null                  |
| `session_token`   | string   | not null, indexed, unique |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |

Associations:
* `has_many reviews`
* `has_many cart_items through cart`
* `has_one cart`

## `items` 
| column name  | data type| constraint            |
|--------------|----------|-----------------------|
| `id`         | integer  | not null, primary key |
| `name`       | string   | not null              |
| `price`      | float    | not null              |
| `created_at` | datetime | not null              |
| `updated_at` | datetime | not null              |

Associations:
* `has_many reviews`
* `belongs_to cart`
* `belongs_to users`

## `carts`
| column name   | data type | constraint                     |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `author_id`   | integer   | not null, indexed, foreign key |
| `item_id`     | integer   | not null, indexed, foreign key |
| `description` | string    | not null                       |
| `rating`      | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

Associations:
* `user_id` refers to `users`
* `cart_item_id` refers to `items`
* `has_many cart_items`
* `belongs_to user`

### `reviews`
| column name   | data type | constraint                     |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `author_id`   | integer   | not null, indexed, foreign key |
| `item_id`     | integer   | not null, indexed, foreign key |
| `description` | string    |                      |
| `rating`      | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

Associations:
* `author_id` refers to `users`
* `item_id` refers to `items`
* `belongs_to items`
* `belongs_to user`
