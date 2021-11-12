# Database Schema
# `Users Table`
|  Column Name | Data Type  | Details  |
|---|---|---|
| `id`  | integer  | 	not null, primary key  |
| `name`  | string  | not null  |
| `email`  | string  | not null, indexed, unique  |
| `bio`  | text  | optional  |
| `password_digest`  | string  | not null  |
| `session_token`  | string  | not null, indexed, unique  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

* index on email, unique: true
* index on session_token, unique: true

# `Listings Table`
|  Column Name | Data Type  | Details  |
|---|---|---|
|  `id` | integer  | not null, primary key  |
| `title`  | string  | not null  |
| `description`  | text  | not null  |
| `host_id`  | integer  | not null, unique, indexed  |
| `street_address`  | string  | not null  |
| `city`  | string  | not null  |
| `country`  | string  | not null  |
| `postal_code`  | integer  | not null  |
| `longitude`  | integer  | not null  |
| `latitude`  | integer  | not null  |
| `price`  | integer  | not null  |
| `num_of_beds`  | integer  | not null  |
| `cat_friendly`  | boolean  | not null  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

# `Reviews Table`
|  Column Name | Data Type  | Details  |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `reviewer_id` | integer  | not null, indexed     |
| `listing_id`  | integer  | not null, indexed     |
| `rating`      | integer  | not null, min 1 max 5 |
| `body`        | text     | not null              |
| `created_at`  | datetime | not null              |
| `updated_at`  | datetime | not null              |
* index on `reviewer_id`
* index on `listing_id`
