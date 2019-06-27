
# Desire Design Documents

* [Schema](https://github.com/casindog/FullStack-Project/wiki/schema)
* [Sample State](https://github.com/casindog/FullStack-Project/wiki/sample-state)



###  `users`

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`order_history`|array|not null|
|`review_id`|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on `email, unique: true`
* index on `session_token, unique: true`
* `review_id` references reviews
* index on `review_id`

### `products`

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`original_price`|string|not null|
|`price`|string|not null|
|`discount`|string|not null|
|`purchased_count`|integer|not null|
|`verified`|boolean|not null|
|`fast_shipping`|boolean|not null|
|`almost_gone`|boolean|not null|
|`just_shipping`|boolean|not null|
|`seller_id`|integer|not null, indexed, foreign key|

* seller_id references sellers
* index on `seller_id`

### `sellers`

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`name`|string|not null, unique|
|`rating`|float|not null|
|`review_id`|string|not null, indexed, foreign key|

* `review_id` references reviews
* index on `review_id`

### `reviews`

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`comment`|string|not null|
|`user_id`|integer|not null, indexed, foreign key|
|`product_id`|integer|not null, indexed, foreign key|

* `user_id` references users
* `product_id` references products
* index on `user_id`
* index on `product_id`

### `shopping_carts`

|column name|data type|details|
|---|---|---|
|`user_id`|integer|not null, indexed, foreign key|
|`product_id`|integer|not null, indexed, foreign key|

* `user_id` references users
* `product_id` references products
* index on `user_id`
* index on `product_id`


### `wish_list`

|column name|data type|details|
|---|---|---|
|`user_id`|integer|not null, foreign key|
|`product_id`|integer|not null, foreign key|

* `user_id` references users
* `product_id` references products
* index on `user_id`
* index on `product_id`

