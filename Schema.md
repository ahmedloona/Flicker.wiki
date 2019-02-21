`Users`

| column_name     | data_type     | details                   |
|-----------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, unique, indexed         |
| `email`           | string        | not null, unique, indexed  |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, unique, indexed|
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
|                 |               |                           |
| create_index    | username      | unique:true               |
| create_index    | session_token | unique:true               |

* index on `username, unique: true`
* index on `session_token, unique: true`
* index on `email, unique: true`