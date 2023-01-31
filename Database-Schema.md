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

* `email` unique: true, index: true
* `session_token` unique: true, index: true
* `has_one cart`
* `has_many reviews`


## `cart`
| column name | datatype |  details |
| ----------- | :------: | -------- |
| `id`        | bigint   | not null, primary key |
| `item_id`   | bigint   | not null, indexed, foreign key |
| `owner_id`  | bigint   | not null, indexed, foreign key, unique |

* `item_id` references `items`
* `owner_id` references `users`
* `item_id` index: true
* `owner_id` unique: true, index: true
* `belongs_to owner`
* `has_many items`


## `items`
| column name | datatype |  details |
| ----------- | :------: | -------- |
| `id`        | bigint   | not null, primary key |
| `cart_id`   | int      | not null, indexed, foreign key |
| `item_name` | string   | not null |
| `price`     | float    | not null |
| `quantity`  | bigint   | not null, indexed |

* `cart_id` references `cart`
* `cart_id` index: true
* `quantity` index: true
* `belongs_to carts`
* `has_many reviews`

// do I need one for reviewers as a unique id?

## `reviews`
| column name | datatype |  details |
| ----------- | :------: | -------- |
| `id`        | bigint   | not null, primary key |
| `item_id`   | bigint   | not null, indexed, foreign key |
| `author_id` | bigint   | not null, indexed, foreign key |
| `title`     | string   | not null |
| `body`      | text     | not null |
| `rating`    | int      | not null |

* `item_id` references `items`
* `author_id` references `users`
* `item_id` index: true
* `author_id` index: true
* `belongs_to item`
* `belongs_to author`