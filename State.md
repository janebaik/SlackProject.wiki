```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "janeB",
                email: "jane@gmail.com",
                userImage: "images_url_path",
                message: [1,2,3],
                //name_channel: "general",
                directMessageId: [1]
            }, 
            2: {
                id: 2,
                username: "shawnD",
                email: "shawn@gmail.com",
                defaultImage: null, (but a default avatar will be added, so the value will not actually be null)
                message: [],
                //name_channel: "general",
                directMessageId: []
            }
        }

        messages: {
            1: {
                id: 1,
                message: "Hello, I'm Jane and new here!",
                timeDate: Aug, 19, 2020,
                timePosted: 10:11pm,
                userId: 1,
                channelId: 1
            },
            2: {
                id: 2,
                message: "Hello, This is my first time here too ",
                timePosted: date.time,
                timeDate: Aug, 19, 2020,
                timePosted: 11:11pm,
                userId: 2,
                channelId: 1
            },
            3: {
                id: 3,
                message: "Hey Guy! ",
                timeDate: Aug, 19, 2020,
                timePosted: 11:14pm,
                userId: 2,
                channelId: 2
            }
        }

        channel: {
            1: {
                id: 1,
                name: "General",
                status_public: "true"
                topic: null,
                description: null,
                authorId: [1],
                userId: [1,2,3],
                messageId: [1,2],
 
            },
            2: {
                id: 2,
                name: "Private General",
                status_public: "false"
                topic: "General Meep",
                description: "Hey friends Welcome to my Generals!",
                authorId: [1],
                userId: [1,2,3],
                messageId: 
 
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