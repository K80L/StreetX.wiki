# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up
+ `GET /api/users/:id` - get a user's portfolio. Shows items on sale, gains/loss, total market value

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `products`
+ `GET /api/products` - get all products
+ `GET /api/product/:id` - get a single product i.e. jordan 1 Retro High Obsidian
+ `POST /api/products` - create a new product for sale
+ `PATCH /api/products/:id` - edit a product on sale
+ `DELETE /api/products/:id` - remove a product on sale

### `following_list`
+ `GET /api/following_list` - return current user's following_list items
+ `POST /api/following_list` - add item to following_list
+ `DELETE /api/following_list/:id` - remove item from following_list

### `search`
+ `GET /api/search` - return items from a search