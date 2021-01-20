##  Users
| column name     | data type | details               |
|-----------------|-----------|------------------------|
| id              | integer   | not null, primary key  |
| username        | string    | not null               |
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
| topic        | string     | not null              |
| created_at   | datetime   | not null, unique      |
| updated_at   | datetime   | not null, unique      |
| author_id    | id         | indexed               |
| username_id  | id         | not null, indexed     |
| message_id   | id         | not null, indexed     |

* has_many_association: user_id 
 > * one user can have many channels associated with them 
 > * one channel cannot have multiple of same users 

* has_many_polymorphic: message_id
 > * Many messages to one channel
 > * Messages have one channel own (one message cannot have many channels)  

## Direct Message
| column name      | data type  | details               |
|------------------|------------|-----------------------|
|  id              | integer    | not null, primary key |
| name             | string     | not null              |
| created_at       | datetime   | not null, unique      |
| updated_at       | datetime   | not null, unique      |
| username_id      | integer    | not null, indexed     |
| message_id       | id         | not null, indexed     |

* has_many_association: user_id 
 > * one user can have many direct messages associated with them 
 > * one direct message cannot have multiple of same users 

* has_many_polymorphic: message_id 
 > * Many messages to one DM
 > * Messages have one DM own (one message cannot have many DM)  

**note: Photos, files, videos will be covered will ActiveStorage**

## Message
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| message          | string    | not null              |
| username_id      | integer   | not null, index       |
| messageable_id   | bigint    | index                 |
| messageable_type | string    | index                 |
| created_at       | datetime  | not null, unique      |
| updated_at       | datetime  | not null, unique      |

* has_many_association: user_id
 > * one user can have many messages associated with them 
 > * one message cannot have multiple of same users 

* belongs_to polymorphic (message -> channels )(message -> dm )

