# Database Schema  

## `Users`  
| Column Name     | Data Type | Details     |
|-----------------|-----------|-------------|
| username        | string    | null: false |
| email           | string    | null: false |
| password_digest | string    | null: false |
| session_token   | string    | null: false |
| timestamps      |           |             |
- has_many `created_servers`
- has_many `invited_servers` (Join Table)
   - has_many `joined_servers` through `invited_servers`
- has_many `messages`
***
- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

## `Servers`  
| Column Name | Data Type | Details        |
|-------------|-----------|-------------   |
| name        | string    | null: false    |
| owner_id    | integer   | null: false    |
| private     | boolean   |                |
| timestamps  |           |                |
- owner_id belongs_to `owner` (User Model)
- has_many `invited_users` (Join Table)
  - has_many `users` through `invited_users`
***
- index on `owner_id`

## `User_Servers`
| Column Name | Data Type | Details     |
|-------------|-----------|-------------|
| server_id   | integer   | null: false |
| user_id     | integer   | null: false |
| timestamps  |           |             |
- server_id belongs_to `server`
- user_id belongs_to `user`
***
- index on `user_id`
- index on `server_id`

## `Channels`  
| Column Name | Data Type | Details     |
|-------------|-----------|-------------|
| name        | string    | null: false |
| server_id   | integer   | null: false |
| timestamps  |           |             |
- server_id belongs_to `server`
- has_many `messages`
***
- index on `server_id`

## `Messages`
| Column Name | Data Type | Details                       |
|-------------|-----------|-------------------------------|
| body        | string    | null: false                   |
| edited      | boolean   | null: false, default: false | |
| author_id   | integer   | null: false                   |
| channel_id  | integer   | null: false                   |
| timestamps  |           |                               |
- author_id belongs_to `User`
- channel_id belongs_to `Channel`
***
- index on `author_id`
- index on `channel_id`