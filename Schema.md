# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, email, unique: true`
+ index on `session_token, unique: true`
  
## `listings`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`               | string    | not null                       |
| `location`               | string    | not null                       |
| `lat`               | float    | not null, indexed                       |
| `long`               | float    | not null, indexed                       |
| `price`               | integer    | not null                       |
| `user_id`          | integer   | not null, indexed, foreign key |
| `images`          | array   | not null |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ index on `user_id`
+ index on `lat`
+ index on `long`
  
## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `listing_id`        | integer   | not null, indexed, foreign key |    
| `rating`        | integer   | not null |             
| `review_body`        | text   | not null |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `listing_id` references `listings`
+ index on `listing_id`
+ index on `user_id`

## `listing_availabilities`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `listing_id`        | integer   | not null, indexed, foreign key |    
| `start_date`        | datetime   | not null, indexed |             
| `end_date`        | datetime   | not null, indexed |
| `status`        | string   | not null |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `listing_id` references `listings`
+ index on `listing_id`
+ index on `start_date` 
+ index on `end_date`

## `bookings`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `listing_id`        | integer   | not null, indexed, foreign key |    
| `start_date`        | datetime   | not null, indexed |             
| `end_date`        | datetime   | not null, indexed |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `listing_id` references `listings`
+ index on `user_id` 
+ index on `listing_id`
+ index on `start_date`
+ index on `end_date`