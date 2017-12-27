# Database Schema

## `users`
| Column Name | Datatype | Details |
| ----------- | -------- | ------- |
| id          | integer  | not null, primary key |
| first_name     | string  | not null, indexed |
| last_name     | string  | not null, indexed |
| email     | string  | not null, indexed |
| password_digest     | string  | not null |
| session_token     | string  | not null |
| image_url     | string  | |
| body | text | |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* has_many spots
* has_many reviews
* has_many bookings

## `spots`
| Column Name | Datatype | Details |
| ----------- | -------- | ------- |
| id          | integer  | not null, primary key |
| title     | string  | not null, indexed |
| address     | string  | not null |
| body     | text  | not null |
| image_url     | string  | not null |
| host_id     | integer  | not null |
| guests     | integer  | not null |
| amenities  | string | array true, default [] |
| price | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* belongs_to host
* has_many bookings
* has_many reviews

## `bookings`

| Column Name | Datatype | Details |
| ----------- | -------- | ------- |
| id          | integer  | not null, primary key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
| start_date | date | not null and must be before end_date |
| end_date | date | not null and must be after start_date |
| spot_id | integer | not null, foreign key, indexed |
| booker_id | integer | not null, foreign key, indexed |

* belongs_to booker
* belongs_to spot

## `reviews`

| Column Name | Datatype | Details |
| ----------- | -------- | ------- |
| id          | integer  | not null, primary key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
| title | string| not null |
| body | text | not null |
| author_id | integer | not null, foreign key |
| spot_id | integer | not null, foreign key |

* belongs_to author
* belongs_to spot