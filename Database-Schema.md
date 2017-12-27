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