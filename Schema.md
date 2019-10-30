Schema:
    
## `Users`
| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| **`id`**              | integer   | not null, primary key     |
| **`username`**        | string    | not null, indexed         |
| **`email`**           | string    | not null, indexed, unique |
| **`password_digest`** | string    | not null                  |
| **`session_token`**   | string    | not null, indexed, unique |
| **`friends_ids`**     | integer   | foreign key               |
| **`servers_ids`**     | integer   | foreign key               |
| **`created_at`**      | datetime  | not null                  |
| **`updated_at`**      | datetime  | not null                  |

* `friends_ids` references `users`
* `servers_ids` references `servers`
* add index on username, unique: true
* add index on email
* add index on session_token, unique: true
    
## `Servers`

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| **`id`**         | integer   | not null, primary key |
| **`owner`**      | integer   | not null, foreign key |
| **`name`**       | string    | not null, indexed     |
| **`channels`**   | integer   | indexed, foreign key  |
| **`created_at`** | datetime  | not null              |
| **`updated_at`** | datetime  | not null              |

* `owner` references `users`
* `channels` references `channels`
* add index on name, unique: true

## `Channels`
| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| **`id`**           | integer   | not null, primary key   |
| **`title`**        | string    | not null                |
| **`server_id`**    | integer   | not null, foreign key   |
| **`messages_ids`** | integer   | foreign key             |
| **`created_at`**   | datetime  | not null                |
| **`updated_at`**   | datetime  | not null                |

* `server_id` references `Servers`
* `messages_ids` references `Messages`

## `Messages`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| **`id`**         | integer   | not null, primary key          |
| **`author`**     | string    | not null, indexed, foreign key |
| **`text`**       | text      | not null                       |
| **`created_at`** | datetime  | not null                       |
| **`updated_at`** | datetime  | not null                       |

* `author` references `users`



Is this joins table needed, since I have an author in the message itself?
I will not be looking for messages from users.
## `Messages`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| **`id`**         | integer   | not null, primary key          |
| **`user`**       | integer   | not null, indexed, foreign key |
| **`message`**    | integer   | not null, foreign key          |
| **`created_at`** | datetime  | not null                       |
| **`updated_at`** | datetime  | not null                       |