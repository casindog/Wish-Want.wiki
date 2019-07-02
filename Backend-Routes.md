## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

## `users`
* `GET /api/users/:id` - returns the user wishlist
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `product`
* `GET /api/products` - index page for products view
* `GET /api/products/:id` - show page for a product

## `reviews`
* `POST /api/products` - user leaves a product review and/or rating
* `DELETE /api/products` - user removes a review

## `cart` 
* `POST /api/cart/` - user adds an item into the cart
* `DELETE /api/cart/` - user removes an item from the cart