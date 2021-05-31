<img src="https://user-images.githubusercontent.com/58532396/120148867-7e28b780-c1ae-11eb-8e29-4176c97cda8e.png" alt="Radiant database schema" width="70%">

### `Users`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | int       | not null, primary key |
| username        | string    | not null              |
| email           | string    | not null              |
| hashed_password | string    | not null              |

### `Products`
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | int       | not null, primary key |
| product_name     | string    | not null              |
| brand_name       | string    | not null              |
| skincare_step    | string    |                       |
| application_area | string    |                       |
| target           | string    |                       |
| am_use           | boolean   | not null              |
| pm_use           | boolean   | not null              |
| description      | text      | not null              |
| ingredients      | text      |                       |
| img_url          | string    |                       |

### `Entries`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| img_url     | string    |                       |
| description | text      | not null              |
| rating      | int       |                       |
| am_products | text      |                       |
| pm_products | text      |                       |
| user_id     | int       | not null              |
| created_at  | date      | not null              |
* `user_id` references `Users` table

### `Routines`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | int       | not null, primary key |
| routine_type | string    | not null              |
| user_id      | int       | not null              |
* `user_id` references `Users` table

### `RoutineProducts`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| routine_id  | int       | not null              |
| product_id  | int       | not null              |
* `routine_id` references `Routines` table
* `product_id` references `Products` table