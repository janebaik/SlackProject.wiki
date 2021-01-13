# HTML
```
GET / StaticPagesController#root
```
# API Endpoints
* ### Users
| HTTP VERB   | PATH                      | ACTION  | USED FOR                                      |
|-------------|---------------------------|---------|-----------------------------------------------|
| GET         | ```/api/users```          | index   | returns the users when searched in the navbar |
| GET         | ```/api/users/:id```      | show    | returns the user searched for                 |
| POST        | ```/api/users```          | create  | creates new users and adds into database      |
| GET         | ```/api/users/:id/edit``` | edit    | returns a form for editing user info          |
| PATH or PUT | ```/api/users/:id```      | update  | when user updates name (or photo?)            |
| DELETE      | ```/api/users/:id```      | destroy | delete specific user                          |

* Note: I understand get for specific user (i think), but I dont understand get for multiple users..and I also dont understand how I am suppose to relate it back to the user because when a user searches for a user and presses enter, a dm pops up instead
* Question: Do I need a http verb for sign up link? 

* ### Channel
| HTTP VERB   | PATH                         | ACTION  | USED FOR                               |
|-------------|------------------------------|---------|----------------------------------------|
| GET         | ```/api/channels```          | index   | returns all the channels               |
| GET         | ```/api/channels/:id```      | show    | returns the channel searched for       |
| POST        | ```/api/channels```          | create  | creates a new channel and adds into db |
| DELETE      | ```/api/channels/:id```      | destroy | delete specific channel                |

> I am not sure if I add edit and update for channels, I think the person who made the channel might be able to change the names\

| HTTP VERB   | PATH                         | ACTION  | USED FOR                               |
|-------------|------------------------------|---------|----------------------------------------|
| GET         | ```/api/channels/:id/edit``` | edit    | returns a form for editing channel     |
| PATH or PUT | ```/api/channels/:id```      | update  | for updating the channel info          |

* ### Message
| HTTP VERB | PATH                         | ACTION  | USED FOR                                |
|-----------|------------------------------|---------|-----------------------------------------|
| GET       | ```/api/messages```          | index   | returns all the message                 |
| GET       | ```/api/messages/:id```      | show    | returns the messages searched for       |
| GET       | ```/api/messages/:id/edit``` | edit    | allows user to edit their message       |
| POST      | ```/api/messages```          | create  | creates a new messages and adds into db |
| DELETE    | ```/api/messages/:id```      | destroy | delete specific messages                |

* ### USERS SESSION
| HTTP VERB | PATH                    | ACTION  | USED FOR                                |
|-----------|-------------------------|---------|-----------------------------------------|
| GET       | ```/api/session```      | ...     | logs in                                 |
| DELETE    | ```/api/session```      | destroy | log out                                 |

* #### EMOJI MESSAGE
| HTTP VERB | PATH                         | ACTION  | USED FOR                                |
|-----------|------------------------------|---------|-----------------------------------------|
| POST      | ```/api/emojis```            | index   | adds emojis                             |
| DELETE    | ```/api/emojis/:id```        | destroy | removes emojis                          |

* Note: emoji doesnt need a get, it comes with message
