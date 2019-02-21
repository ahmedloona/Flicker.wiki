# Table of Contents
1. [Tables](#tables)
2. [Joins Tables](#joins-tables) 

## <a name="tables"></a>Tables

### `Users`

| column_name     | data_type     | details                   |
|-----------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, unique, indexed         |
| `email`           | string        | not null, unique, indexed  |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, unique, indexed|
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  

* index on `username, unique: true`
* index on `session_token, unique: true`
* index on `email, unique: true`

### `Photos`

| column_name   | data_type | details               |
|---------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `user_id`       | integer   | not null, foreign key, indexed              |
| `caption`       | string    |                       |
| `date taken`    | datetime  |                       |
| `date uploaded` | datetime  |                       |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |

* index on `user_id`

### `Albums`

| column_name  | data_type | details                        |
|--------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `user_id`      | integer   | not null, foreign key, indexed |
| `name`         | string    | not null                       |
| `description`  | text      | optional                       |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       

* index on `user_id`

### `Tags`

| column_name  | data_type | details               |
|--------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `name`        | string    | not null              |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

* index on `name, unique:true`

### `Comments`

| column_name | data_type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, foreign key, indexed |
| `photo_id`    | integer   | not null, foreign key, indexed |
| `body`        | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `user_id`
* index on `photo_id`

***

## <a name="joins-tables"></a>Joins Tables


### `Photos And Albums`

| column_name | data_type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `photo_id`    | integer   | not null              |
| `album_id`    | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* index on `photo_id`
* index on `album_id`

### `Photos And Tags`

| column_name | data_type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| photo_id    | integer   | not null              |
| tag_id      | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on `photo_id`
* index on `tag_id`