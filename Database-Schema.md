![Database Schema](https://github.com/jdrichardsappacad/mod-5-extra-resources/blob/main/assets/dbschemas/flickr.jpg?raw=true)

## Users
| **column name**     | **data type** | **details**               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| email           | string    | not null, unique      |
| profile_pic     | string    | nullable              |
| hashed_password | string    | not null              |


## Images
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| description | text      | not null              |
| image_url   | string    | not null              |
| user_id     | integer   | not null, foreign key |

* `user_id` references `users` table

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

## Album__Images
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| image_id    | integer   | not null, foreign key|
| album_id    | integer   | not null, foreign key|
* `album_id` references `albums` table
* `image_id` references `images` table