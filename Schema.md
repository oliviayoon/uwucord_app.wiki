# Database Schema

## users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed |
| user_number        | integer    | not null, indexed |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on [:username, :user_number], unique: true
* index on email, unique: true
* index on session_token, unique: true

## servers

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed              |
| invite | string    | not null, indexed, unique              |
| owner_id    | integer   | not null, indexed, foreign_key |
| private     | boolean   | not null, default: false       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* owner_id references users
* index on owner_id
* index on invite_code, unique: true
* :private, inclusion: { in: [:true, :false] }

## channels

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| is_dm?      | boolean   | not null, default: false       |
| server_id   | integer   | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* server_id references servers
* index on [:server_id, :name], unique: true

## messages

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| author_id   | integer   | not null, foreign_key |
| channel_id  | integer   | not null, foreign_key |
| body        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* author_id references users
* channel_id references channels

## server_users

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign_key |
| server_id   | integer   | not null, foreign_key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* user_id references users
* server_id references servers

## channel_users

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign_key |
| channel_id   | integer   | not null, foreign_key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* user_id references users
* channel_id references channels

## friends

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| friend_id1     | integer   | not null, foreign_key |
| friend_id2   | integer   | not null, foreign_key |

* friend_id1 references users
* friend_id2 references users