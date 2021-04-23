# Database Schema

## `users`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| user_id         | int       | not null, primary key |
| credential      | string    | not null, unique      |
| hashed_password | string    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## `posts`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| title       | string    | not null              |
| description | string    | not null              |
| gallery     | array     | not null              |
| user_id     | int       | not null, foreign key |
| activity_id | int       | not null, foreign key |
| state_id | int       | not null, foreign key |
| created_at  | datetime  | not null              |
- `user_id` references `user` table
- `activity_id` references `activity` table
- `state_id` references `states` table

## `comments`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| content     | text      | not null              |
| user_id     | int       | not null, foreign key |
| post_id     | int       | not null, foreign key |
| created_at  | datetime  | not null              |
- `user_id` references `user` table
- `post_id` references `post` table

## `states`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| name        | string    | not null              |

## `activity`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| name        | string    | not null              |