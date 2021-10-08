![Database Schema](https://github.com/jdrichardsappacad/mod-5-extra-resources/blob/main/assets/dbschemas/flickr.jpg?raw=true)

## Users
| **column name**     | **data type** | **details**               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| email           | string    | not null, unique      |
| hashed_password | string    | not null              |

* Potentially could add a profile pic

## Images
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| image_url   | string    | not null              |
| user_id     | integer   | not null, foreign key |
| album_id    | integer   | foreign key           |
* `user_id` references `users` table
* `album_id ` references `albums` table
* Potentially could add a description

## Comments
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| image_id    | integer   | not null, foreign key |
| comment      | text     | not null              |
* `user_id` references `users` table
* `image_id` references `images` table

## Albums
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| title       | string    | not null              |
* `user_id` references `users` table