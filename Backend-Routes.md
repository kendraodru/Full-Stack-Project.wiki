# Backend Routes
## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - sign up: creates a new user account

### `session`
* `POST /api/session` - log in: allows an existing users to log in
* `DELETE /api/session` - log out: allows the current user to log out

### `products`
* `GET /api/products` - returns all products with basic info
* `GET /api/products/:id` - return a single product, with all of it's associated data attached
* `GET /api/carts/cart_id/products` - returns all the products within a cart

### `cart`
* `GET /api/cart/:cart_id` -returns the cart
* `POST /api/cart/:cart_id` -creates a new cart

## `cartitems`
* `POST /api/cart_items - adds items to the cart`
* `DELETE /api/cart_items - deletes items front the cart`

