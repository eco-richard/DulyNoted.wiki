# Data Base Schema

## `users`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| first_name  | string    |                       |
| last_name   | string    |                       |
| email       | string    | not null, unique      |
| password    | string    | not null              |
| created_at  | string    | not null              |
| updated_ at | string    | not null              |

Each user may create an account with only a email and a password.
The password will be hashed for security.

## `notes`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| notebook_id | integer   | not null, foreign key |
| title       | string    | not null,             |
| body        | string    | not null              |
| created_at  | string    | not null              |
| updated_ at | string    | not null              |

* `user_id` references the `users` table in a one-to-many relationship:
  * Each user may have many notes
* `notebook_id` references the `notebooks` table in a one-to-many relationship:
  * Each notebook may have many notes

## `notebooks`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| title       | string    | not null,             |
| created_at  | string    | not null              |
| updated_ at | string    | not null              |

* `user_id` references the `users` table in a one-to-many relationship:
  * Each user may have many notebooks

## `tags`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| note_id     | intege    | not null, foreign key |
| tag         | string    | not null,             |

* `note_id` references the `notes` table in a one-to-many relationship:
  * Each note may have many tags.

