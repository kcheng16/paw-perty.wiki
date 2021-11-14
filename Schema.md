# Database Schema
# `users table`
|  column name | data type  | details  |
|---|---|---|
| `id`  | integer  | 	not null, primary key  |
| `username`  | string  | not null  |
| `email`  | string  | not null, indexed, unique  |
| `bio`  | text  | optional  |
| `password_digest`  | string  | not null  |
| `session_token`  | string  | not null, indexed, unique  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

# `listings table`
|  column name | data type  | details  |
|---|---|---|
|  `id` | integer  | not null, primary key  |
| `title`  | string  | not null  |
| `description`  | text  | not null  |
| `host_id`  | integer  | not null, unique, indexed  |
| `street_address`  | string  | not null, unique  |
| `city`  | string  | not null  |
| `postal_code`  | integer  | not null  |
| `country`  | string  | not null  |
| `longitude`  | float | not null  |
| `latitude`  | float | not null  |
| `price`  | integer  | not null  |
| `num_of_beds`  | integer  | not null  |
| `cat_friendly`  | boolean  | not null  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

* `host_id` references `users`

# `reservations table`
|  column name | data type  | details  |
|-----------------|----------|-----------------------|
| `id`            | integer  | not null, primary key |
| `start_date`    | datetime | not null              |
| `end_date`      | datetime | not null              |
| `guest_id`      | integer  | not null, indexed     |
| `listing_id`    | integer  | not null, indexed     |
| `num_of_guests` | integer  | not null, min 1       |
| `created_at`    | datetime | not null              |
| `updated_at`    | datetime | not null              |

* `guest_id` references `users`
* `listing_id` references `listings`
* index on `guest_id`
* index on `listing_id`

# `reviews table`
|  column name | data type  | details  |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `reviewer_id` | integer  | not null, indexed     |
| `listing_id`  | integer  | not null, indexed     |
| `rating`      | integer  | not null, min 1 max 5 |
| `body`        | text     | not null              |
| `created_at`  | datetime | not null              |
| `updated_at`  | datetime | not null              |

* `reviewer_id` references `users`
* `listing_id` references `listings`
* index on `reviewer_id, unique: true`
* index on `listing_id, unique: true`
