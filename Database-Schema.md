Database Schema for Datcord - Discord Clone:

![Datcord Database Schema Image](https://media.discordapp.net/attachments/1072663876040146944/1076260576784822303/image.png?width=1670&height=890)

users

| column_name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| username        | string    | not null                  |
| hashed_password | string    | not null                  |
| display_pic     | string    | not null                  |
| theme           | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

servers

| column_name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| owner_id    | int       | not null, foreign key |
| icon_url    | string    | not null              |
| description | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

channels

| column_name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| server_id   | integer   | not null, foreign key |
| category    | boolean   | not null              |
| is_private  | boolean   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

server_members

| column_name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| server_id   | integer   | not null, foreign key |
| nickname    | string    | not null              |
| role        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

channel_messages

| column_name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| sender_id   | integer   | not null, foreign key |
| channel_id  | integer   | not null, foreign key |
| message     | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

friendships

| column_name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| sender_id   | integer   | not null              |
| friend_id   | integer   | not null              |
| role        | string    | not null              |

direct_messages

| column_name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| sender_id   | integer   | not null, foreign key |
| friend_id   | integer   | not null, foreign key |
| message     | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |