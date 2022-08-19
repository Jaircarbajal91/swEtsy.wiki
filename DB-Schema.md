![image](https://user-images.githubusercontent.com/28913072/185651260-f0062482-a27b-4d97-98be-4a68112fc82b.png)


  
## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null, unique             |
| email       | string    | not null,       unique |
| hashedpwd   | string    | not null	              |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |


## `products`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| owner_id    | integer   | not null                  |
| name		  | string    | not null                  |
| description | string    | not null                  |
| image| string    |                  |
| price       | float     | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

* `owner_id` references `users` table of the column `users.id`

## `reviews`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id    | integer   | not null                  |
| product_id    | integer   | not null                  |
| review_body| string    |                  |
| stars        | int | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

* `user_id` references `users` table of the column `users.id`
* `product_id` references `users` table of the column `products.id`

## `cart`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id    | integer   | not null                  |
| product_id    | integer   | not null                  |
| quantity| int | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

* `user_id` references `users` table of the column `users.id`
* `product_id` references `users` table of the column `products.id`