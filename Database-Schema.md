# Users
* id: integer
* email: string
* password_digest: string
* first_name: string
* last_name: string
* phone_number: string
* image_url: string
* session_token: string
* host: boolean

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`        | string    | not null, indexed         |
| `password_digest`           | string    | not null, indexed, unique |
| `first_name`         | string    | not null                  |             
| `last_name` | string    | not null                  |
| `phone_number`   | string    | not null, indexed, unique |
| `image_url`      | datetime  | not null                  |
| `session_token`      | datetime  | not null                  |

# Locations
* id: integer
* host_id: integer
* title: string
* description: text
* address: string
* price: integer
* image_url: string
* guests: integer
* rooms: integer
* baths: integer

# Reviews
* id: integer
* user_id: integer
* location_id: integer
* title: string
* body: text

# Bookings
* id: integer
* user_id: integer
* location_id: integer
* start_date: date
* end_date: date