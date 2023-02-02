## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` User information list - used to populate information user's reviews
* `POST /api/users` User Sign-Up
* `PATCH /api/users` Update User information - password, email

### `session`
* `GET /api/session` Restore current session
* `POST /api/session` Log-in
* `DELETE /api/session` Log-out

### `items`
* `GET /api/items` Returns item list - used in Front Page listings and Search
* `GET /api/item/:id` - Returns item information - for Item show page

### `carts`
* `GET /api/carts/:owner_id` Returns cart information - used to build User's cart
* `POST /api/carts` Create join row between item and user - add item to cart
* `GET /api/carts/:id` Return cart join - item information in a User's cart
* `PATCH /api/carts/:id` Edits cart join - used to update quantity of item
* `DELETE /api/carts/:id` Removes an item from User's cart

### `reviews`
* `GET /api/reviews` Returns reviews - used to build Item's reviews
* `POST /api/reviews` Create join row between item and user - post review
* `GET /api/reviews/:id` Return review information - to be viewed on item page
* `PATCH /api/reviews/:id` Edits review - only when logged in to owner's id
* `DELETE /api/reviews/:id` Delete review - only when logged in to owner's id
