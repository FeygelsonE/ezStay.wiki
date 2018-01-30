# Users
| Name              | Data Type | Details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null                  |
| `password_digest` | string    | not null                  |
| `first_name`      | string    | not null                  |             
| `last_name`       | string    | not null                  |
| `phone_number`    | string    |                           |
| `image_url`       | string    | not null                  |
| `session_token`   | string    | not null                  |
| `host`            | boolean   | default false             |

# Locations
| Name              | Data Type | Details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `host_id`         | integer   | not null, foreign key     |
| `title`           | string    | not null                  |
| `description`     | string    |                           |             
| `address`         | string    | not null                  |
| `price`           | integer   | not null                  |
| `image_url`       | string    |                           |
| `guests`          | integer   | not null                  |
| `rooms`           | integer   | not null                  |
| `baths`           | integer   | not null                  |

# Reviews
| Name              | Data Type | Details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, foreign key     |
| `location_id`     | integer   | not null, foreign key, index     |             
| `title`           | string    | not null                  |
| `body`            | text      | not null                  |

# Bookings
| Name              | Data Type | Details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, foreign key     |
| `location_id`     | integer   | not null, foreign key, index     |             
| `start_date`      | date      | not null                  |
| `end_date`        | date      | not null                  |