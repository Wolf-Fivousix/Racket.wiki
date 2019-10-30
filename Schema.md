Schema:
    
Users

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| **`id`**              | integer   | not null, primary key     |
| **`username`**        | string    | not null, indexed         |
| **`email`**           | string    | not null, indexed, unique |
| **`password_digest`** | string    | not null                  |
| **`session_token`**   | string    | not null, indexed, unique |
| **`friends_ids`**     | integer   |                           |
| **`servers_ids`**     | integer   |                           |
| **`created_at`**      | datetime  | not null                  |
| **`updated_at`**      | datetime  | not null                  |

    add_index :users, :email, unique: true
    add_index :users, :session_token, unique: true
    
Servers
    t.string :name, null: false
    t.integer :members, null: false
    t.integer :messages

    add_index :servers, :name, unique: true
Message
    t.integer :author, null: false
    t.text :body, null: false

================================