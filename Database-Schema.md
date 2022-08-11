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
* `has_many cart_products through cart`
* `has_one cart`

## `products` 
| column name  | data type| constraint            |
|--------------|----------|-----------------------|
| `id`         | integer  | not null, primary key |
| `name`       | string   | not null              |
| `category`   | string   | not null              |
| `description`| text     | not null              |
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
| `owner_id`    | integer   | not null, indexed, foreign key |
| `product_id`  | integer   | not null, indexed, foreign key |
| `quantity`    | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

Associations:
* `owner_id` refers to `users`
* `product_id` refers to `product`
* `has_many cart_products`
* `belongs_to user`

### `reviews`
| column name   | data type | constraint                     |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `author_id`   | integer   | not null, indexed, foreign key |
| `product_id`  | integer   | not null, indexed, foreign key |
| `description` | text      |                                |
| `rating`      | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

Associations:
* `author_id` refers to `users`
* `product_id` refers to `products`
* `belongs_to products`
* `belongs_to user`
