# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `country_code`    | string    | not null                  |
| `phone_number`    | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `city`            | string    | not null                  |
| `state`           | string    | not null                  |
| `zip_code`        | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `phone_number, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many hosted_listings`
+ `has_many reservations`
<!-- BONUS: -->
<!-- + `has_many saved_listings` -->

## `listings`

| column name         | data type | details                                |
|---------------------|-----------|----------------------------------------|
| `id`                | bigint    | not null, primary key                  |
| `title`             | string    | not null                               |
| `host_id`           | bigint    | not null, indexed, foreign key         |
| `latitude`          | number    | not null                               |
| `longitude`         | number    | not null                               |
| `address`           | string    | not null                               |
| `city`              | string    | not null                               |
| `state`             | string    | not null                               |
| `zip_code`          | string    | not null                               |
| `num_beds`          | tinyint   | not null                               |
| `num_baths`         | tinyint   | not null                               |
| `max_guests`        | tinyint   | not null                               |
| `max_children`      | tinyint   | not null                               |
| `max_pets`          | tinyint   | not null                               |
| `check_in_time`     | time      | not null                               |
| `check_out_time`    | time      | not null                               |
| `description`       | text      | not null                               |
| `base_nightly_rate` | number    | not null                               |
| `created_at`        | datetime  | not null                               |
| `updated_at`        | datetime  | not null                               |

+ `host_id` references `users`
+ index on `host_id`
+ `belongs_to host`
+ `has_many reservations`
<!-- Prices will be in USD in MVP -->

## `reservations`

| column name           | data type | details                                |
|-----------------------|-----------|----------------------------------------|
| `id`                  | bigint    | not null, primary key                  |
| `title`               | string    | not null, unique                       |
| `reserver_id`         | bigint    | not null, indexed, foreign key         |
| `listing_id`          | bigint    | not null, indexed, foreign key         |
| `start_date`          | datetime  | not null                               |
| `end_date`            | datetime  | not null                               |
| `guest_num_adults`    | tinyint   | not null                               |
| `guest_num_children`  | tinyint   | not null                               |
| `guest_num_infants`   | tinyint   | not null                               |
| `guest_num_pets`      | tinyint   | not null                               |
| `base_nightly_rate`   | number    | not null                               |
| `created_at`          | datetime  | not null                               |
| `updated_at`          | datetime  | not null                               |

+ `reserver_id` references `users`
+ `listing_id` references `listings`
+ index on `reserver_id`
+ index on `listing_id`
+ `belongs_to reserver`
+ `belongs_to listing`
+ `has_one reservation_review`
+ `has_one guest_review`
<!-- a listing's max guests counts adults and children, not infants. -->
<!-- guest_num_adults minimum 1. -->
<!-- no children / infants / pets allowed tied to listing's max children / pets -->

## `reservation_reviews`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `reservation_id`  | bigint    | not null, indexed, foreign key |
| `reviewer_id`     | bigint    | not null, indexed, foreign key |
| `body`            | text      | not null                       |
| `private_message` | text      |                                |
| `overall_rating`  | integer   | not null                       |
| `cleanliness`     | integer   | not null                       |
| `communication`   | integer   | not null                       |
| `checkin`         | integer   | not null                       |
| `accuracy`        | integer   | not null                       |
| `location`        | integer   | not null                       |
| `value`           | integer   | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `reservation_id` references `reservations`
+ index on `reservation_id`
+ `belongs_to reservation`
<!-- is rating the avg of subcategory ratings (e.g. cleanliness etc), or its own independent score? Answer: separate -->
<!-- will keep host reply to reviews as separate table as bonus feature, not as an column in reservation_reviews table as needs its own timestamp -->

## `guest_reviews`

| column name           | data type | details                        |
|-----------------------|-----------|--------------------------------|
| `id`                  | bigint    | not null, primary key          |
| `reservation_id`      | bigint    | not null, indexed, foreign key |
| `body`                | text      | not null                       |
| `private_message`     | text      |                                |
| `overall_rating`      | integer   | not null                       |
| `cleanliness`         | integer   | not null                       |
| `communication`       | integer   | not null                       |
| `respect_rules`       | integer   | not null                       |
| `recommend`           | boolean   | not null                       |
| `created_at`          | datetime  | not null                       |
| `updated_at`          | datetime  | not null                       |

+ `reservation_id` references `reservations`
+ index on `reservation_id`
+ `belongs_to reservation`

<!-- respect_rules represents a 1-5 rating on whether guest observed house rules -->
<!-- include through_source has_many associations? -->