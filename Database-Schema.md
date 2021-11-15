# [Database Diagram](https://dbdiagram.io/d/6189bf3802cf5d186b4c3fcf)

## users
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| hashed_password | string    | not null              |
| email           | string    | not null, unique      |
| first_name      | string    | not null              |
| last_name       | string    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## genres
| column | data type | details               |
|--------|-----------|-----------------------|
| id     | integer   | not null, primary key |
| name   | string    | not null, unique      |
| created_at      | datetime  | not null     |
| updated_at      | datetime  | not null     |

## authors
| column    | data type | details               |
|-----------|-----------|-----------------------|
| id        | integer   | not null, primary key |
| name      | varchar   | not null              |
| biography | text      | not null              |
| photo     | varchar   |                       |

## books
| column      | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| author_id   | integer   | not null, foreign key |
| summary     | text      | not null              |
| genre_id    | integer   | not null, foreign key |
| cover_photo | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `author_id` references `authors` table
* `genre_id` references `genres` table

## bookshelves
| column     | data type | details               |
|------------|-----------|-----------------------|
| id         | integer   | not null, primary key |
| name       | string    | not null, unique      |
| user_id    | integer   | not null, foreign key |
| created_at | datetime  | not null              |
| updated_at | datetime  | not null              |

* `user_id` references `users` table

## books_on_bookshelves
| column       | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| book_id      | integer   | not null, foreign key |
| bookshelf_id | integer   | not null, foreign key |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* `book_id` references `books` table
* `bookshelf_id` references `bookshelves` table

## reviews
| column        | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| review_header | varchar   | not null              |
| review_body   | text      | not null              |
| user_id       | integer   | not null, foreign key |
| book_id       | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_id` references `users` table
* `book_id` references `books` table

## ratings
| column     | data type | details               |
|------------|-----------|-----------------------|
| id         | integer   | not null, primary key |
| value      | integer   | not null              |
| user_id    | integer   | not null, foreign key |
| book_id    | integer   | not null, foreign key |
| created_at | datetime  | not null              |
| updated_at | datetime  | not null              |

* `user_id` references `users` table
* `book_id` references `books` table