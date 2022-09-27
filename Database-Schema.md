![schema](https://raw.githubusercontent.com/jrchew15/word-whys/main/documentation-images/wordwhysdb.png)

 ** Users Table **
| Column          | Data Types | Details       |
| --------------- | ---------- | ------------- |
| id              | integer    | primary key   |
| email           | string     | not null      |
| name            | string     | not null      |
| hashed_password | string     | not null      |
| profile_picture | string     | image url     |
| theme           | string     | light or dark |
| created_at      | date       | not null      |

 ** Wordgons Table **
| Column       | Data Types | Details     |
| ------------ | ---------- | ----------- |
| id           | integer    | primary key |
| user_id      | integer    | foreign key |
| letters      | string     | length: 9   | 
| num_attempts | integer    | not null    |
| puzzle_day   | date       |             |
*user_id references users table

** WordgonSessions Table **
| Column       | Data Types | Details     |
| --------- | -------- | ------- |
| id           | integer    | primary key |
| puzzle_id | integer    | foreign key |
| user_id     | integer    | foreign key |
| guesses      | string     |       |
| num_guesses       | integer     |             |
*puzzle_id references wordgons table
*user_id references users table

** Comments Table **
| Column       | Data Types | Details     |
| ------ | ------ | ------ |
| id           | integer    | primary key |
| puzzle_id | integer    | foreign key |
| user_id     | integer    | foreign key |
| body         | string     | not null    |
| reply_to     | integer    | foreign key |
| created_at   | date       |             |
*puzzle_id references puzzles table
*user_id references users table
*reply_to references comments table