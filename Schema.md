# Database Schema  

## `Users`  
| Column Name     | Data Type | Details     |   |   |
|-----------------|-----------|-------------|---|---|
| username        | string    | null: false |   |   |
| email           | string    | null: false |   |   |
| password_digest | string    | null: false |   |   |
| session_token   | string    | null: false |   |   |
| timestamps      |           |             |   |   |
- has_many `owned_servers` (Joins Table)
  - has_many `created_servers` through `servers`
- belongs_to `joined_servers`
- has_many `messages`
***
- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

## `Servers`  
| Column Name | Data Type | Details     |   |   |
|-------------|-----------|-------------|---|---|
| name        | string    | null: false |   |   |
| user_id     | integer   | null: false |   |   |
| owner_id    | integer   |             |   |   |
| timestamps  |           |             |   |   |
- owner_id `belongs_to owner` (User Model)
- user_id `belongs_to invited_users` (Joins Table)
  - has_many `Users through invited_users`
***
- index on `user_id`

## `User_Servers`
| Column Name | Data Type | Details     |   |   |
|-------------|-----------|-------------|---|---|
| server_id   | integer   | null: false |   |   |
| user_id     | integer   | null: false |   |   |
| timestamps  |           |             |   |   |
- server_id `belongs_to server`
- user_id `belongs_to user`
***
- index on `user_id`
- index on `server_id`

## `Channels`  
| Column Name | Data Type | Details     |   |   |
|-------------|-----------|-------------|---|---|
| name        | string    | null: false |   |   |
| server_id   | integer   | null: false |   |   |
| timestamps  |           |             |   |   |
- server_id `belongs_to server`
- has_many `messages`
***
- index on `server_id`

## `Messages`
| Column Name | Data Type | Details     |   |   |
|-------------|-----------|-------------|---|---|
| body        | string    | null: false |   |   |
| author_id   | integer   | null: false |   |   |
| channel_id  | integer   | null: false |   |   |
| timestamps  |           |             |   |   |
- author_id `belongs_to User`
- channel_id `belongs_to Channel`
***
- index on `author_id`
- index on `channel_id`