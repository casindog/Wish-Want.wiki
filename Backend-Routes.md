## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

## `users`
* `GET /api/users` - returns the user wishlist
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `reviews`
* `POST /api/products` - user leaves a product review & rating

## `shopping_cart`
* `POST /api/cart/:product_id` - user adds an item into the cart
* `DELETE /api/cart/:product_id` - user removes an item from the cart