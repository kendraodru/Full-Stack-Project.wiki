# Backend Routes
## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - shows the user account details
* `POST /api/users` - sign up: creates a new user account

### `session`
* `POST /api/session` - log in: allows an existing users to log in
* `DELETE /api/session` - log out: allows the current user to log out

### `products`
* `GET /api/products` - returns all products with basic info
* `GET /api/products/:productName` - return a single product, with all of it's associated data attached

### `cart`
* `GET /api/cart/:cart_id` -returns the cart
* `POST /api/cart/:cart_id` -creates a new cart

