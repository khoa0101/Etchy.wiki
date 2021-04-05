# HTML
* `GET/` `StaticPagesController#root`
# API Endpoints
### `users`
* `GET /api/users/:id` - return the user information, posted products, and shopping cart
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `products`
* `GET /api/products` - return relevant products (filtered by `data`/`params`)
* `GET /api/products/:id` - return product
* `POST /api/products` - create product
* `PATCH /api/products/:id` - edit product
* `DELETE /api/products/:id` - remove product
### `cart`
* `GET /api/carts/:id` - return cart
* `POST /api/carts` - create cart
* `PATCH /api/carts/:id` - edit cart
* `DELETE /api/carts/:id` - remove cart
### `comments`
* `GET /api/comments` - return relevant comments (filtered by `data`/`params`)
* `GET /api/comments/:id` - return comment
* `POST /api/comments` - create comment
* `PATCH /api/comments/:id` - edit comment
* `DELETE /api/comments/:id` - remove comment 

