```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "janeB",
                email: "jane@gmail.com",
                defaultImage: "images_url_path",
                message: [1,2,3],
                nameChannel: "general",
                directmessage: "Megan McNulty"
            }, 
            2: {
                id: 2,
                username: "shawnD",
                email: "shawn@gmail.com",
                defaultImage: null, (but a default avatar will be added, so the value will not actually be null)
                message: null,
                nameChannel: "general",
                directmessage: null
            }
        }

        messages: {
            1: {
                id: 1,
                message: "Hello, I'm Jane and new here!"
                // userid  Note: I am not sure if i am suppose to add a userId to messages since users will have the message association ( i think it should tie to the user)
            },
            2 {
                id: 2,
                message: "Hello, This is my first time here too "
            }
        }
        messageEmoji: {
            1: {
                id: 1.
                userID: 2,
                messageID: 1
            }
        }

        channel: {
            1: {
                id: 1,
                nameChannel: "general",
                statusPublic: "true"
                userId: [1,2,3]  //(Everyone in the db) Note: I am not sure if i am suppose to add a userId to channels since users will have the nameChannel association ( i think both makes sense to me so I am not sure which one fits better)
            },
            2{
                id: 2,
                nameChannel: "privateChannel",
                statusPublic: "flase",
                userId: [1,2]   //(only those who are added)
            }
        },
        errors: {
            login: ["Incorrect username and password combination"],
            channelForm: ["Name of the channel cannot be blank"],["Please choose if channel will be public or private"]
            },
        session: {currentuserid:1}
    }
}

```