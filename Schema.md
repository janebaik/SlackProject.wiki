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

* Note: have a hard time implementing this

## Channels
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| nameChannel | string     | not null, unique      |
| status      | boolean    | not null              |
| username_id | id         | not null, indexed     |
| message_id  | id         | not null, indexed     |

## Direct Message
| column name   | data type  | details               |
|---------------|------------|-----------------------|
| id            | integer    | not null, primary key |
| directmessage | string     | not null              |
| username_id   | integer    | not null              |


**note: Photos, files, videos will be covered will ActiveStorage**
