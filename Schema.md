Welcome to the yuutubu wiki!
## `users`
| column name | data type | details |
| --- | --- |  --- |
| id | integer | not null, primary key |
| username | string | not null, indexed |
| username_number | integer | not null, indexed |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on `[:username, :username_number]`, unique: true
* index on `:email`, unique: true
* index on `:session_token`, unique: true

## `videos`
| column name | data type | details |
| --- | --- |  --- |
| id | integer | not null, primary key |
| channel_id | integer | not null, foreign_key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* for now it seems youtube API can call videos based on id alone
* video belongs to channel

## `comments`
| column name | data type | details |
| --- | --- |  --- |
| id | integer | not null, primary key |
| video_id | integer | not null, foreign key |
| user_id | integer | not null ,foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on '[:user_id, :video_id]', unique: true
* user_id references users
* video_id references videos


## `likes/dislikes`
| column name | data type | details |
| --- | --- |  --- |
| id  | integer | not null, primary key |
| video_id | integer | not null, foreign key |
| user_id | integer | not null ,foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on '[:user_id, :video_id]', unique: true
* user_id references users
* video_id references videos
* at this time likes and dislikes are separate tables, but formatted similarly
* functions like a join table 
* may be polymorphic to add the like/dislike feature to comments.

 
## `views`
| column name | data type | details |
| --- | --- |  --- |
| id  | integer | not null, primary key |
| video_id | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* video_id references videos

## `channels`
| column name | data type | details |
| --- | --- |  --- |
| id  | integer | not null, primary key |
| user_id | integer | not null, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |
* user_id references users, unique for now; every user gets 1 channel

## `subscriptions`
| column name | data type | details |
| --- | --- |  --- |
| id  | integer | not null, primary key |
| user_id | integer | not null, foreign key|
| channel_id | integer |  not null, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |
* functions like a join table
* user_id references user
* channel_id references channel
* user can have many subscription
* channel has many subscribers


