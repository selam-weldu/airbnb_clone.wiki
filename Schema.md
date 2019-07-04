## `users`

| `column_name`   |`data_type`| `details`                 |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |



## `spots`

|`column_name`|`data_type`| `details`                      |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| type        | string    |                                |
| description | text      |                                |
| `host_id`   | integer   | not null, indexed, foreign key |
| price       | float     | not null                       |
| num_rooms   | integer   |                                |
| num_bedrooms| integer   |                                |
| num_beds    | integer   |                                |
| num_guests  | integer   |                                |
| amenities_id| array     | not null                       |
|`location_id`| integer   | not null, indexed, foreign key |
| address     | string    | not null, indexed, unique      |
| address     | string    | not null, indexed, unique      |
| address     | string    | not null, indexed, unique      |
| address     | string    | not null, indexed, unique      |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

   * `host_id` foreign key from users table 
   * `location_id` foreign key from locations table

## `bookings`

|`column_name` |`data_type`| `details`                      |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| `guest_id`   | integer   | not null, indexed, foreign key |
| `spot_id`    | integer   | not null, indexed, foreign key |
| is_available | boolean   | not null, default: true        |
| start_date   | date      | not null                       |
| end_date     | date      | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

   * `guest_id` foreign key from users table
   * `spot_id` foreign key from spots table

## `reviews`

|`column_name`|`data_type`| `details`                      |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | text      | not null                       |
| rating      | integer   | not null                       |
| `spot_id`   | integer   | not null, indexed, foreign key |
| `author_id` | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

   * `author_id` foreign key from users table
   * `spot_id` foreign key from spots table

## `locations`

|`column_name` |`data_type`| `details`                      |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| name         | string    | not null                       |
| `spot_id`    | integer   | not null, indexed, foreign key |
| longitude    | float     | not null                       |
| latitude     | float     | not null                       |
| city         | string    | not null                       |
| neighborhood | string    | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

   * `spot_id` foreign key from spots table

## `amenities`

|`column_name` |`data_type`| `details`                      |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| name         | string    | not null                       |
| `spot_id`    | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

  * `spot_id` foreign key from spots table
