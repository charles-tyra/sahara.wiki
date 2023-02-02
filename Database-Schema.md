# Database Schema - PostgreSQL

## `users`

| column name | datatype |  details |
| ----------- | :------: | -------- |
| `id`        | bigint   | not null, primary key |
| `email`     | string   | not null, indexed, unique |
| `first_name`| string   | not null |
| `last_name` | string   | not null |
| `password_digest`| string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at`| datetime | not null |
| `updated_at`| datetime | not null |

* `email` unique: true, index: true
* `session_token` unique: true, index: true
* `has_one cart`
* `has_many reviews`


## `cart`
| column name | datatype |  details |
| ----------- | :------: | -------- |
| `id`        | bigint   | not null, primary key |
| `item_id`   | bigint   | not null, indexed, foreign key |
| `owner_id`  | bigint   | not null, indexed, foreign key |
| `quantity`  | int      | not null |
| `created_at`| datetime | not null |
| `updated_at`| datetime | not null |

* `item_id` references `items`
* `owner_id` references `users`
*  index on `[:item_id, :owner_id]`, unique: true
* `item_id` index: true
* `owner_id` index: true
* `belongs_to owner`
* `belongs_to item`


## `items`
| column name | datatype |  details |
| ----------- | :------: | -------- |
| `id`        | bigint   | not null, primary key |
| `item_name` | string   | not null |
| `image_url` | string   | not null |
| `price`     | float    | not null |
| `description`| text    | not null |
| `created_at`| datetime | not null |
| `updated_at`| datetime | not null |

* `cart_id` references `cart`
* `cart_id` index: true
* `quantity` index: true
* `has_many carts`
* `has_many reviews`


## `reviews`
| column name | datatype |  details |
| ----------- | :------: | -------- |
| `id`        | bigint   | not null, primary key |
| `item_id`   | bigint   | not null, indexed, foreign key |
| `author_id` | bigint   | not null, indexed, foreign key |
| `title`     | string   | not null |
| `body`      | text     | not null |
| `rating`    | int      | not null |
| `created_at`| datetime | not null |
| `updated_at`| datetime | not null |

* `item_id` references `items`
* `author_id` references `users`
*  index on `[:item_id, :author_id]`, unique: true
* `belongs_to item`
* `belongs_to author`