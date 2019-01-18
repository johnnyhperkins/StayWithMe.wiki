# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
  
## `listings`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`          | integer   | not null, indexed, foreign key |
| `title`               | string    | not null                       |
| `thumb_img`               | string    |                     |
| `address`               | text    | not null, indexed          |
| `lat`               | float    | not null, indexed                       |
| `long`               | float    | not null, indexed                       |
| `price`               | integer    | not null, indexed                    |
| `description`               | text    | not null, indexed                    |
| `max_guests`               | integer    | not null, indexed                    |
| `images`          | array   |  |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
  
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
+ index on `[:user_id, :listing_id], unique: true`

## `listing_availabilities`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `listing_id`        | integer   | not null, indexed, foreign key |    
| `start_date`        | datetime   | not null, indexed |             
| `end_date`        | datetime   | not null, indexed |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `listing_id` references `listings`

## `bookings`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `listing_id`        | integer   | not null, indexed, foreign key |
| `guest_count`        | integer   | not null, indexed |
| `status`        | string   | not null | 
| `start_date`        | datetime   | not null, indexed |             
| `end_date`        | datetime   | not null, indexed |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `listing_id` references `listings`

## `home_types`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`         | integer   | not null, indexed |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `listings_home_types_join`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `listing_id`         | integer   | not null, indexed, foreign_key |
| `home_type_id`         | integer   | not null, indexed, foreign_key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `listing_id` references `listings`
+ `home_type_id` references `home_types`

## `amenities`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`         | integer   | not null, indexed |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `listings_amenities_join`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `listing_id`         | integer   | not null, indexed, foreign_key |
| `amenity_id`         | integer   | not null, indexed, foreign_key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `listing_id` references `listings`
+ `amenity_id` references `amenities`