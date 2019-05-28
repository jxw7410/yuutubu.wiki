Welcome to the yuutubu wiki!
## `users`
| column name | data type | details |
| --- | --- |  --- |
| id | integer | not null, primary key |
| username | string | not null, indexed |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on `:email`, unique: true
* index on `:session_token`, unique: true

## `channels`
| column name | data type | details |
| --- | --- |  --- |
| id  | integer | not null, primary key |
| name | string | not null |
| user_id | integer | not null, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |
* user_id references user
* users can have multiple channels

## `videos`
| column name | data type | details |
| --- | --- |  --- |
| id | integer | not null, primary key |
| title | string | not null |
| user_id | integer | not null |
| channel_id | integer | not null, foreign_key|
| created_at | datetime | not null |
| updated_at | datetime | not null |
* May use AWS to store videos, and other db things
* video belongs to channel
* video belongs to a uploader (user)
* can be searched 

## `comments`
| column name | data type | details |
| --- | --- |  --- |
| id | integer | not null, primary key |
| body | text | not null |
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
* may be polymorphic to add the like/dislike feature to comments. (BONUS) 

 
## `views`
| column name | data type | details |
| --- | --- |  --- |
| id  | integer | not null, primary key |
| video_id | integer | not null, foreign key |
| user_id | integer | not null, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |
* video_id references videos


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


