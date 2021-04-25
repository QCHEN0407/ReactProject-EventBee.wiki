# Database Schema

## `users`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | int       | not null, primary key |
| username        | string    | unique                |
| email           | string    | unique                |
| hashed_password | string    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## `events`
npx sequelize model:generate --name Event --attributes title:string,description:string,event_img:string,event_date:date,location:string,lat:decimal,long:decimal,creater_id:integer
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| title       | string    | not null              |
| description | string    | not null              |
| event_img   | string    | not null              |
| event_date  | datetime  | not null              |
| location    | string    | not null              |
| lat         | decimal   |                       |
| long        | decimal   |                       |
| creater_id  | int       | not null, foreign key |
- `creater_id` references `users` table

## `tickets`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| event_id    | int       | not null, foreign key |
| title       | string    | not null              |
| price       | decimal   | not null              |
| description | string    | not null              |
- `event_id` references `events` table

## `registrations`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| user_id     | int       | not null, foreign key |
| ticket_id   | int       | not null, foreign key |
| quantity    | int       | not null              |
- `ticket_id` references `tickets` table
- `user_id` references `users` table

## `bookmarks`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| user_id     | int       | not null, foreign key |
| event_id    | int       | not null, foreign key |
- `event_id` references `event` table
- `user_id` references `users` table

## `categories`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | int       | not null, primary key |
| category_name| string    | not null              |

## `tags`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| category_id | int       | not null, foreign key |
| event_id    | int       | not null, foreign key |
- `event_id` references `events` table
- `category_id` references `categories` table
