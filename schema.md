# Database Schema

###  `users`

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `email, unique: true`
* index on `session_token, unique: true`

### `products`

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`name`|string|not null|
|`original_price`|string|not null|
|`discount_price`|string|not null|
|`transactions`|integer|not null|
|`verified`|boolean|not null|
|`fast_shipping`|boolean|not null|
|`almost_gone`|boolean|not null|
|`just_shipping`|boolean|not null|
|`type`|string|not null|
|`size`|string|bonus|
|`color`|string|bonus|
|`seller_id`|integer|not null, indexed, foreign key|

* seller_id references sellers
* index on `seller_id`

### `discounts`
|column name|data type|details|
|---|---|---|
|`duration`|date|not null|
|`product_id`|integer|not null, indexed, foreign key|
|`discount_price`|string|not null|

* product_id references products
* index on `product_id`

### `transactions
|column name|data type|details|
|---|---|---|
|`product_id`|integer|not null, indexed, foreign key|
|`buyer_id`|integer|not null, indexed, foreign key|

* product_id references products
* index on `product_id`
* buyer_id references users
* index on `buyer_id`

### `categories`
|column name|data type|details|
|---|---|---|
|`category_id`|integer|not null, primary key|
|`category`|string|not null|

### `product_categories`
|column name|data type|details|
|---|---|---|
|`product_id`|integer|not null, indexed, foreign key|
|`category_id`|integer|not null, indexed, foreign key|

* product_id references products
* index on `product_id`
* category_id references categories
* index on `category_id`

### `sellers`

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`name`|string|not null, unique|

### `reviews`

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`comment`|string|not null|
|`rating`|integer|not null, default: 0|
|`user_id`|integer|not null, indexed, foreign key|
|`product_id`|integer|not null, indexed, foreign key|

* `user_id` references users
* `product_id` references products
* index on `user_id`
* index on `product_id`

### `shopping_carts`

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`product_id`|integer|not null, indexed, foreign key|

* `user_id` references users
* `product_id` references products
* index on `user_id`
* index on `product_id`


### `wish_lists`

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, foreign key|
|`product_id`|integer|not null, foreign key|

* `user_id` references users
* `product_id` references products
* index on `user_id`
* index on `product_id`

