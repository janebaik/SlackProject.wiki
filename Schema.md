##  Users
| column name     | data type | details                |
|-----------------|-----------|------------------------|
| id              | integer   | not null, primary key  |
| username        | string    | not null, index        |
| email           | string    | not null, unique, index|
| password_digest | string    | not null               |
| session_token   | string    | not null, unique,index |
| created_at      | datetime  | not null               |
| updated_at      | datetime  | not null               |

* Photo must be attached with user

## Channels
| column name  | data type  | details               |
|--------------|------------|-----------------------|
| id           | integer    | not null, primary key |
| name         | string     | not null, unique      |
| status_public| boolean    | not null              |
| topic        | text       |                       |
| description  | text       |                       |
| created_at   | datetime   | not null              |
| updated_at   | datetime   | not null              |
| author_id    | id         | indexed               |
| user_id      | id         | indexed               |
| message_id   | id         | not null, indexed    |

* belongs_to: author_id
 > * one user can delete/rename channels 

* has_many_polymorphic: message_id
 > * Many messages to one channel
 > * Messages have one channel own (one message cannot have many channels)  

### Users and Channels Join Table
| column name | data type | details                  |
|-------------|-----------|--------------------------|
| user_id     | integer   | not null, unique indexed |
| channel_id  | integer   | not null, unique indexed |

## Direct Message
| column name      | data type  | details               |
|------------------|------------|-----------------------|
|  id              | integer    | not null, primary key |
| created_at       | datetime   | not null              |
| updated_at       | datetime   | not null              |
| message_id       | id         | not null, indexed     |

* has_many_polymorphic: message_id 
 > * Many messages to one DM
 > * Messages have one DM own (one message cannot have many DM)  

### Users and Direct Message Join Table
| column name | data type | details                  |
|-------------|-----------|--------------------------|
| user_id     | integer   | not null, unique indexed |
| message_id  | integer   | not null, unique indexed |

**note: Photos, files, videos will be covered will ActiveStorage**

## Message
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| message          | string    | not null              |
| username_id      | integer   | not null, index       |
| messageable_id   | bigint    | index, not null       |
| messageable_type | string    | index, not null       |
| created_at       | datetime  | not null              |
| updated_at       | datetime  | not null              |

* belongs_to: user_id
 > * one user can have many messages associated with them 
 > * one message cannot have multiple of same users 

* belongs_to polymorphic (message -> channels )(message -> dm )

