## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |



## `spots`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| type        | string    | not null                       |
| description | text      | not null                       |
| host_id     | integer   | not null, indexed, foreign key |
| price       | float     | not null                       |
| type        | string    | not null                       |
| num_rooms   | integer   | not null                       |
| num_bedrooms| integer   | not null                       |
| num_beds    | integer   | not null                       |
| num_guests  | integer   | not null                       |
| amenities_id| array     | not null                       |
| location_id | integer   | not null, indexed, foreign key |
| address     | string    | not null, indexed, unique      |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |



## `bookings`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| guest_id     | integer   | not null, indexed, foreign key |
| spot_id      | integer   | not null, indexed, foreign key |
| is_available | boolean   | not null, default: true        |
| start_date   | date      | not null                       |
| end_date     | date      | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |



## `reviews`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | text      | not null                       |
| rating      | integer   | not null                       |
| spot_id     | integer   | not null, indexed, foreign key |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |



## `locations`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| name         | string    | not null                       |
| spot_id      | integer   | not null, indexed, foreign key |
| longitude    | float     | not null                       |
| latitude     | float     | not null                       |
| city         | string    | not null                       |
| neighborhood | string    | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |


## `amenities`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| name         | string    | not null                       |
| spot_id      | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |


## `photos`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| host_id      | integer   | not null, indexed, foreign key |
| spot_id      | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |