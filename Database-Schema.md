# [Database Diagram](https://dbdiagram.io/d/6189bf3802cf5d186b4c3fcf)

## Users
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| hashed_password | binary    | not null              |
| email           | string    | not null, unique      |
| first_name      | string    | not null              |
| last_name       | string    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## Genres
| column | data type | details               |
|--------|-----------|-----------------------|
| id     | integer   | not null, primary key |
| name   | string    | not null, unique      |

## Books
| column      | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| author      | string    | not null              |
| genre_id    | integer   | not null, foreign key |
| cover_photo | string    | not null              |

* `genre_id` references `genre` table

