# Database Schema  

## `Users`  
| Column Name     | Data Type | Details     |   |   |
|-----------------|-----------|-------------|---|---|
| username        | string    | null: false |   |   |
| password_digest | string    | null: false |   |   |
| session_token   | string    | null: false |   |   |
| timestamps      |           |             |   |   |

## `Servers`  
| Column Name | Data Type | Details     |   |   |
|-------------|-----------|-------------|---|---|
| name        | string    | null: false |   |   |
| user_id     | integer   | null: false |   |   |