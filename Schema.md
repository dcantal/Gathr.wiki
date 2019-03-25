# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `bio`             | text      |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username
+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `groups`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed, unique |
| `hometown`        | string    | not null, indexed         |        
| `description`     | text      | not null, indexed         |
| `website`         | string    |                           |
| `private`         | boolean   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `name, unique: true`
+ index on `hometown`
+ index on `description`

## `memberships`
| column name       | data type | details                          |
|:------------------|:---------:|:---------------------------------|
| `id`              | integer   | not null, primary key            |
| `member_id`       | integer   | not null, indexed, foreign key   |
| `group_id`        | integer   | not null, indexed, foreign key   |
| `organizer`       | boolean   | not null                         |                  
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |

+ index on `member_id`
+ index on `group_id`

## `events`
| column name       | data type | details                         |
|:------------------|:---------:|:--------------------------------|
| `id`              | integer   | not null, primary key           |
| `group_id`        | integer   | not null, indexed, foreign key  |
| `name`            | string    | not null, indexed               |
| `description`     | text .    | not null, indexed               |
| `start_time`      | datetime  | not null, indexed               |
| `end_time`        | datetime  | not null, indexed               |        
| `latitude`        | float     | not null, indexed               | 
| `longitude`       | float     | not null, indexed               | 
| `private`         | boolean   | not null                        |   
| `created_at`      | datetime  | not null                        |
| `updated_at`      | datetime  | not null                        |

+ index on `name`
+ index on `description`
+ index on `latitude`
+ index on `longitude`
+ index on `start_time`
+ index on `end_time`

## `rsvps`
| column name       | data type | details                          |
|:------------------|:---------:|:---------------------------------|
| `id`              | integer   | not null, primary key            |
| `user_id`         | integer   | not null, indexed, foreign key   |
| `event_id`        | integer   | not null, indexed, foreign key   |
| `organizer`       | boolean   | not null                         |                  
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |

+ index on `member_id`
+ index on `group_id`


***

# Bonus

## `interests`
| column name       | data type | details                          |
|:------------------|:---------:|:---------------------------------|
| `id`              | integer   | not null, primary key            |
| `name`            | string    | not null, indexed                |
| `picture_url`     | string    | not null                         |                
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |

+ index on `name`

## `user_interests`
| column name       | data type | details                          |
|:------------------|:---------:|:---------------------------------|
| `id`              | integer   | not null, primary key            |
| `user_id`         | integer   | not null, indexed, foreign key   |
| `interest_id`     | integer   | not null, indexed, foreign key   |                 
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |

+ index on `user_id`
+ index on `interest_id`

## `group_interests`
| column name       | data type | details                          |
|:------------------|:---------:|:---------------------------------|
| `id`              | integer   | not null, primary key            |
| `group_id`         | integer   | not null, indexed, foreign key   |
| `interest_id`     | integer   | not null, indexed, foreign key   |                 
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |

+ index on `group_id`
+ index on `interest_id`

## `event_interests`
| column name       | data type | details                          |
|:------------------|:---------:|:---------------------------------|
| `id`              | integer   | not null, primary key            |
| `event_id`         | integer   | not null, indexed, foreign key   |
| `interest_id`     | integer   | not null, indexed, foreign key   |                 
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |

+ index on `event_id`
+ index on `interest_id`

