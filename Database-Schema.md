<img src="https://user-images.githubusercontent.com/58532396/120121252-f7e98280-c167-11eb-81c7-4210fc63c3fd.png" alt="Radiant database schema" width="60%">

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
| time_of_use      | string    | not null              |
| description      | text      | not null              |
| ingredients      | text      |                       |
| img_url          | text      |                       |

### `Entries`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| img_url     | text      |                       |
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