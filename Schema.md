# Users Table

| Column Name           | Data Type | Details                   |
|-----------------------|-----------|---------------------------|
| **`id`**              | integer   | not null, primary key     |
| **`username`**        | string    | not null, indexed, unique |
| **`email`**           | string    | not null, indexed, unique |
| **`password_digest`** | string    | not null                  |
| **`session_token`**   | string    | not null, indexed, unique |
| **`created_at`**      | datetime  | not null                  |
| **`updated_at`**      | datetime  | not null                  |

# Camps Table

| Column Name          | Data Types | Details                        |
|----------------------|------------|--------------------------------|
| **`id`**             | integer    | not null, primary key          |
| **`camp_name`**      | string     | not null, indexed, unique      |
| **`user_id`**        | integer    | not null, indexed, foreign_key |
| **`location`**       | string     | not null, indexed              |
| **`max_guests`**     | integer    | not null, indexed              |
| **`availability`**   | boolean    | not null, indexed              |
| **`description`**    | text       | not null                       |
| **`minimum_nights`** | integer    | not null                       |
| **`price`**          | integer    | not null, indexed              |
| **`elevation`**      | integer    | not null, indexed              |
| **`terrain`**        | string     | not null, indexed              |
| **`weather`**        | string     | not null, indexed              |
| **`activities`**     | array      | not null                       |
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

# Bookings

| Column Name        | Data Type | Details                        |
|--------------------|-----------|--------------------------------|
| **`id`**           | integer   | not null, primary key          |
| **`camp_id`**      | integer   | not null, foreign key, indexed |
| **`user_id`**      | integer   | not null, foreign key, indexed |
| **`availability`** | boolean   | not null, default: false       |
| **`check_in`**     | string    | not null                       |
| **`check_out`**    | string    | not null                       |
| **`created_at`**   | datetime  | not null                       |
| **`updated_at`**   | datetime  | not null                       |

# Reviews

| Column Name      | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| **`id`**         | integer   | not null, primary key          |
| **`user_id`**    | integer   | not null, indexed, foreign key |
| **`camp_id`**    | integer   | not null, indexed, foreign key |
| **`title`**      | string    | not null, indexed              |
| **`body`**       | text      | not null                       |
| **`recommends`** | boolean   | not null, default: false       |
| **`thumbs_up`**  | boolean   | not null, default: false       |
| **`created_at`** | datetime  | not null                       |
| **`updated_at`** | datetime  | not null                       |