## Users
| column name     | data type | details                   |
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

## Products
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, indexed, unique |
| category_id | integer   | no null, unique           |
| price       | integer   | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* a product can have many categories

## Description
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, primary key                  |
| product_id  | integer   | not null, indexed, unique, foreign key |
| title       | string    |                                        |
| body        | string    | not null                               |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |

* product_id references the products

## Instructions
| column     | data type | details                   |
|------------|-----------|---------------------------|
| id         | integer   | not null, primary key     |
| product_id | integer   | not null, indexed, unique |
| steps      | array     | not null                  |
| created_at | datetime  | not null                  |
| updated_at | datetime  | not null                  |

*steps will be in array of text. Steps will be in the order to the array's index

## Categories
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## product-categories
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| product_id  | integer   | not null              |
| category_id | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* joins table

## Ingredients
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| product_id  | integer   | not null, unique      |
| body        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

*ingredients list will belong to a product

## Carts
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, primary key                  |
| user_id     | integer   | not null, unique, indexed, foreign_key |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |

## cart-items
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| cart_id     | integer   | not null, indexed, foreign_key |
| product_id  | integer   | not null, indexed, foreign_key |
| quantity    | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* uniqueness constraining on [cart_id, product_id]
*joins table

## Orders 
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| user_id         | integer   | not null, indexed, foreign_key |
| total           | float     | not null                       |
| tracking_number | string    | not null, indexed, unique      |
| status          | string    | not null                       |
| payment_id      | integer   | not null, foreign_key          |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

* a user can have multiple orders
* payments can have multiple orders

## order-product
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, primary key                  |
| order_id    | integer   | not null, indexed, unique, foreign_key |
| product_id  | integer   | not null, indexed, unique, foreign_key |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |

*joins table

## Payments
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| user_id         | integer   | not null, indexed, foreign_key |
| type            | string    | not null                       |
| card_number     | integer   | not null, unique, indexed      |
| expiration_date | datetime  | not null                       |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

* a user can have many payment methods

## Reviews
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

* a user can only make one review
