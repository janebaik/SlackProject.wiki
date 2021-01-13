##  Users
| column name     | data type  | details               |
|-----------------|------------|-----------------------|
| id              | integer    | not null, primary key |
| username        | string     | not null, unique      |
| email           | string     | not null              |
| password_digest | string     | not null              |
| session_token   | string     | not null              |

* Photo must be attached with user

## Message
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| message     | string     | not null              |
| emojis      | integer    |                       |
| username_id | integer    | not null              |
| time_stamp    | datetime   | not nul               |

* has_many_association: user_id (link between message and users) 
 > * one user can have many messages associated with them 
 > * one message cannot have multiple of same users 

* Note: have a hard time implementing this


## Channels
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| nameChannel | string     | not null, unique      |
| statusPublic| boolean    | not null              |
| username_id | id         | not null, indexed     |
| message_id  | id         | not null, indexed     |

* has_many_association: user_id (link between channels and users)
 > * one user can have many channels associated with them 
 > * one channel cannot have multiple of same users 

## Direct Message
| column name   | data type  | details               |
|---------------|------------|-----------------------|
| id            | integer    | not null, primary key |
| directmessage | string     | not null              |
| username_id   | integer    | not null              |
| time_stamp    | datetime   | not nul               |

* has_many_association: user_id (link between channels and users)
 > * one user can have many direct messages associated with them 
 > * one direct message cannot have multiple of same users 

**note: Photos, files, videos will be covered will ActiveStorage**
