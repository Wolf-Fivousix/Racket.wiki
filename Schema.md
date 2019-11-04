## `users`
| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| **`id`**              | integer   | not null, primary key     |
| **`username`**        | string    | not null, indexed         |
| **`email`**           | string    | not null, indexed, unique |
| **`password_digest`** | string    | not null                  |
| **`session_token`**   | string    | not null, indexed, unique |
| **`created_at`**      | datetime  | not null                  |
| **`updated_at`**      | datetime  | not null                  |

* add index on username.
* add index on email, unique: true.
* add index on session_token, unique: true.
    
## `servers`

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| **`id`**         | integer   | not null, primary key |
| **`owner_id`**   | integer   | not null, foreign key |
| **`name`**       | string    | not null, indexed     |
| **`channels`**   | integer   | indexed, foreign key  |
| **`created_at`** | datetime  | not null              |
| **`updated_at`** | datetime  | not null              |

* `owner_id` references `users`.
* `channels` references `channels`.
* add index on name, unique: true.

## `server_members`
| column name        | data type | details                 |
|--------------------|-----------|-------------------------|
| **`id`**           | integer   | not null, primary key   |
| **`server_id`**    | integer   | not null, foreign key   |
| **`user_id`**      | string    | not null, foreign key   |

* `server_id` references `servers`.
* `user_id` references `users`.
* add index on [server_id, user_id], unique: true.

## `channels`
| column name        | data type | details                 |
|--------------------|-----------|-------------------------|
| **`id`**           | integer   | not null, primary key   |
| **`title`**        | string    | not null                |
| **`server_id`**    | integer   | not null, foreign key   |
| **`messages_ids`** | integer   | foreign key             |
| **`created_at`**   | datetime  | not null                |
| **`updated_at`**   | datetime  | not null                |

* `server_id` references `Servers`.
* `messages_ids` references `Messages`.

## `messages`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| **`id`**         | integer   | not null, primary key          |
| **`author_id`**  | string    | not null, indexed, foreign key |
| **`channel_id`** | integer   | not null, indexed, foreign key |
| **`text`**       | text      | not null                       |
| **`created_at`** | datetime  | not null                       |
| **`updated_at`** | datetime  | not null                       |

* `author_id` references `users`.
* `channel_id` references `channels`.