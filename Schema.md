# Postgres Database Schema 

## `users`

| column name | data type | details | 
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `first_name` | string | not null |
| `last_name` | string | not null | 
| `email` | string | not null, indexed, unique |
| `zipcode` | string | not null | 
| `birthday` | date | |
| `month` | string | |
| `day` | string | |
| `year` | string | |
| `photo_url` | string | |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many reviews`


## `reviews`

| column name | data type | details | 
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `body` | text | not null |
|`star_rating`| integer | not null |
| `reviewer_id` | bigint | not null, indexed, foreign key | 
| `restaurant_id` | bigint | not null, indexed, foreign key|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `reviewer_id` references `users`
- `restaurant_id` references `restaurants`
- index on `reviewer_id`
- `belongs_to reviewer`
- `belongs_to restaurant`
- `star_rating` `inclusion: {in: 1..5}`


## `restaurants`

| column name | data type | details | 
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `restaurant_name` | string | not null |
| `latitude` | string | not null|
| `longitude` | string | not null |
| `address` | string | not null |
| `opening_hours` | string | not null|
| `closing_hours` | string | not null |
| `phone_number` | string | not null |
| `cuisine` | string | not null|
| `price` | string | not null |
| `website_link` | string | not null |
| `about_restaurant` | string | not null |
| `photo_url` | string | not null |
| `amenities` | string | not null |
| `overall_rating` | float | |
| `total_num_reviews` | integer | |
| `total_five_star_reviews` | integer | |
| `total_four_star_reviews` | integer | |
| `total_three_star_reviews` | integer | |
| `total_two_star_reviews` | integer | |
| `total_one_star_reviews` | integer | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `has_many reviews`
- index on `restaurant_name`
- index on `opening_hours`
- index on `closing_hours`
- index on `cuisine` 
- index on `price`