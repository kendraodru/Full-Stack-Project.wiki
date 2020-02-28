## `users`
|   column name   | data type |  details                 |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    | no null                   |
| email           | string    | not null, unique, indexed |
| address         | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

 ## `products `
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, indexed, unique |
| description | string    | not null                  |
| instructions| string    | not null                  |
| price       | integer   | not null                  |
| size        | integer   | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |



## `Carts`
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, primary key                  |
| user_id     | integer   | not null, unique, indexed, foreign_key |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |
* a cart belongs to a user through `user_id`

## `cart-items`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| cart_id     | integer   | not null, indexed, foreign_key |
| product_id  | integer   | not null, indexed, foreign_key |
| quantity    | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* uniqueness constraining on [cart_id, product_id]
* joins table

## `reviews`
| column name | data type | details                       |
|-------------|-----------|-------------------------------|
| id          | integer   | not null, primary key         |
| user_id     | integer   | not null, unique, foreign_key |
| product_id  | integer   | not null, foreign_key         |
| title       | string    | not null                      |
| body        | string    | not null                      |
| rating      | integer   | not null                      |
| created_at  | datetime  | not null                      |
| updated_at  | datetime  | not null                      |

* a review belongs to a user and product through `product_id` and `user_id`
