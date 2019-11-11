# `users`

| Column Name           | Data Type | Details                   |
|-----------------------|-----------|---------------------------|
| **`id`**              | integer   | not null, primary key     |
| **`username`**        | string    | not null, indexed, unique |
| **`email`**           | string    | not null, indexed, unique |
| **`first_name`**      | string    | not null, indexed, unique |
| **`last_name`**       | string    | not null, indexed, unique |
| **`password_digest`** | string    | not null                  |
| **`session_token`**   | string    | not null, indexed, unique |
| **`created_at`**      | datetime  | not null                  |
| **`updated_at`**      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


# `camps`

| Column Name          | Data Types | Details                        |
|----------------------|------------|--------------------------------|
| **`id`**             | integer    | not null, primary key          |
| **`camp_name`**      | string     | not null, indexed, unique      |
| **`host_id`**        | integer    | not null, indexed, foreign_key |
| **`location`**       | string     | not null, indexed              |
| **`longitude`**      | float      | not null, indexed              |
| **`latitude`**       | float      | not null, indexed              |
| **`max_guests`**     | integer    | not null, indexed              |
| **`availability`**   | boolean    | not null, indexed              |
| **`description`**    | text       | not null                       |
| **`minimum_nights`** | integer    | not null                       |
| **`price`**          | float      | not null, indexed              |
| **`checkin_time`**   | time       | not null                       |
| **`checkout_time`**  | time       | not null                       |
| **`elevation`**      | integer    | not null, indexed              |
| **`terrain`**        | string     | not null, indexed              |
| **`weather`**        | string     | not null, indexed              |
| **`activities`**     | text       | not null, array: true          |
| **`portable_water`** | boolean    | not null, default: false       |
| **`picnic_tables`**  | boolean    | not null, default: false       |
| **`bins`**           | boolean    | not null, default: false       |
| **`kitchen`**        | boolean    | not null, default: false       |
| **`showers`**        | boolean    | not null, default: false       |
| **`wifi`**           | boolean    | not null, default: false       |
| **`toilet`**         | boolean    | not null, default: false       |
| **`campfires`**      | boolean    | not null, default: false       |
| **`pets`**           | boolean    | not null, default: false       |
| **`lodging_type`**   | string     | not null, indexed              |
| **`created_at`**     | datetime   | not null                       |
| **`updated_at`**     | datetime   | not null                       |

* `host_id` references to `users`
* `has_many` `reviews`
* `has_many` `bookings`
* for type booleans, other than availability, true is if amenity is present
* location refers to the area of the campground (address may be added later or modified)

# `bookings`

| Column Name        | Data Type | Details                        |
|--------------------|-----------|--------------------------------|
| **`id`**           | integer   | not null, primary key          |
| **`camp_id`**      | integer   | not null, foreign key, indexed |
| **`user_id`**      | integer   | not null, foreign key, indexed |
| **`num_guests`**   | integer   | not null                       |
| **`check_in`**     | date      | not null                       |
| **`check_out`**    | date      | not null                       |
| **`created_at`**   | datetime  | not null                       |
| **`updated_at`**   | datetime  | not null                       |

* `user_id` references to `user` booking
* `belongs_to` `user`
* `belongs_to` `camp`
* index on `[:camp_id, :user_id, :check_in, :check_out, unique: true]`

# `reviews`

| Column Name         | Data Type | Details                        |
|---------------------|-----------|--------------------------------|
| **`id`**            | integer   | not null, primary key          |
| **`user_id`**       | integer   | not null, indexed, foreign key |
| **`camp_id`**       | integer   | not null, indexed, foreign key |
| **`title`**         | string    | not null, indexed              |
| **`body`**          | text      | not null                       |
| **`recommends`**    | boolean   | not null, default: false       |
| **`helpful_count`** | integer   | not null, default: false       |
| **`created_at`**    | datetime  | not null                       |
| **`updated_at`**    | datetime  | not null                       |

* `user_id` refers to review's `author`
* `belongs_to` `user` aka the `author`
* `camp_id` refers to the campsite being reviewed
* `belongs_to` camp
