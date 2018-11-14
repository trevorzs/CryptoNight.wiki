
## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null                  |
| `email`           | string    | not null                  |
| `first_name`      | string    | not null                  |  
| `last_name`       | string    | not null                  |           
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
  
## `watchlists` joins table
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, indexed, foreign key |
| `stock_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ `stock_id` references `stocks`
+ index on `user_id`
+ index on `stock_id`

## `transactions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `watchlist_id`       | integer   | not null, indexed, foreign key |
| `stock_id`           | integer   | not null, indexed, foreign key |
| `shares`             | integer   | not null                       |
| `price_per_share`      | integer   | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `watchlist_id` references `watchlists`
+ `stock_id` references `stocks`
+ index on `user_id`
+ index on `stock_id`
  
  
## `stocks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `tag_id`          | integer   | not null, foreign key          |
| `name`            | string    | not null                       | 
| `symbol`          | string    | not null                       | 
| `change`          | string    | not null                       | 
| `details`         | string    | not null                       |            
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
+ `tag_id` references `tag`
+ index on `tag_id`

## `tag`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `stocks` references `stock`

