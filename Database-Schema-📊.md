# **Database Schema** 📊

<img width="781" alt="Fanswap DB schema" src="https://github.com/ckang021/fanswap/assets/104466769/8cde8c05-8dd7-4c9d-947c-b6dcdb9ad349">


## `users`

| column name      | data type    | details                   |

|------------------|--------------|---------------------------|
| id               | integer      | not null, primary key     |
| first_name       | string (30)  | not null                  |
| last_name        | string (30)  | not null                  |
| username         | string(10)   | not null, unique          |
| email            | string(30)   | not null, unique          |
| hashed_password  | string(10)   | not null, unique          |
| created_at       | datetime     | not null                  |
| updated_at       | datetime     | not null                  |

## `product`

| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | not null, primary key |
| name           | string(20)   | not null              |
| price          | string       | not null              |
| description    | string(200)  | not null              |
| preview_image  | string       | not null              |
| owner_id       | integer      | not null, foreign key |
| category_id    | integer      | not null, foreign key |
| created_at     | datetime     | not null              |
| updated_at     | datetime     | not null              |

* `owner_id` references `users` table
* `category_id` references `categories` table

## `categories`
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | not null, primary key |
| name           | string(20)   | not null              |

## `product_images`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| product_id    | integer   | not null              |
| image_file    | string    | not null              |

* `product_id` references `products` table

## `reviews`

| column name   | data type    | details                        |
|---------------|--------------|--------------------------------|
| id            | integer      | not null, primary key          |
| product_id    | integer      | not null, foreign key          |
| owner_id      | integer      | not null, foreign key          |
| review        | string(200)  | not null                       |
| star_rating   | integer      | not null                       |
| created_at    | datetime     | not null                       |
| updated_at    | datetime     | not null                       |

* `user_id` references `users` table
* `product_id` references `product` table

