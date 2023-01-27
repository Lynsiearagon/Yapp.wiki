# Postgres Database Schema 

## `users`

| column name | data type | details | 
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `first_name` | string | not null |
| `last_name` | string | not null | 
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many yapps`


## `yapps`

| column name | data type | details | 
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `body` | string | not null |
| `yapper_id` | bigint | not null, indexed, foreign key | 
| `business_id` | bigint | not null, indexed, foreign key|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `yapper_id` references `users`
- `business_id` references `businesses`
- index on `yapper_id`
- `belongs_to yapper`
- `belongs_to business`


## `businesses`

| column name | data type | details | 
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `yapp_id` | bigint | not null, indexed, foreign key | 
| `yapper_id`| bigint| not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `yapp_id` references `yapps`
- `yapper_id` references 'users'
- index on `yapp_id`
- `has_many yapps`
- `has_many yappers`