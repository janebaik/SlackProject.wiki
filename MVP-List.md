## 1. Hosting on Heroku (01/20/2021)
## 2. Sign-up, log-in/sign-out || User Authentication (01/22/2021, 2 days)
* **Users can sign up, sign in, log out**
* **Users can't access any features(chats & channels) without logging in, They can only try the demo**
* ### Home Page 
  * For users who did not sign in, here they will have the option to demo slack, learn more about slack, and sign into slack
  * Users are able to demo the product by button(without creating an account, they will be able to try out chat, dm, channels)
  * Users are able to be redirected to sign-in page by button
* ### Sign-in/Log-in (Get Started) Page
  * User that is not signed in has option to either create an account, login with account
  * User is able to create an account and is automatically signed in (sign up)
  * User is able to sign in with previous accounts made (sign in)
  * User who is signed in has option to log out of account and is immediately returned back to the homepage (Users who are signed in are 
also able to see all features of sites (live chat, channels, direct messages/team or multi-person dm))
* Users are searchable
* _Note: demo version will allow users to have the same features of channel as those who are logged in_
* _Note: demo version will allow users to have the same features of live chat as those who are logged in_
## 3. Channels (01/24/2021, 2 days)
* Logged in users are able to create channels that are private and public
* When creating a channel, User will fill out the name of the channel(mandatory), description of channel(optional), and status of channel (private or public)(mandatory)
* Each channel will have an info icon that will tell more information about that channel. When the information icon is pressed, a sidebar will indicate to the user information about the channel which is ABOUT: description(option to edit), MEMBERS: member_username, option to add more people. This sidebar will also give the option to leave the channel. 
* Channels will be able to be destroyed and renamed only by the channel author
* Public channels will be accessible to everyone in their team 
* Private channels will only be accessible to those who are added 
* User who created the private channel will be able to add users when creating channels and users and author of channel will automatically "join" that channel
* Users that are members of a channel are allowed to add people to that channel (in which those people will automatically be "joined"). This is true for both private and public 
* Public channels are searchable
* _Note: having access and joining a channel is NOT the same thing. User may be able to have 'access' to a channel by searching for public channels but are not able to post until 'joined' _
## 4. Live Chat (01/25/2021, 1 day)
* Users are able to reply to messages, save messages, edit messages, delete messages
* Users are able to see other User's messages, their replies to messages
* Live Chat will update "live", meaning it will be able to update without refreshing the page
* All Messages will have these attributes attached to them: default pictures, username, timestamps, message
## 5. Direct Message (01/26/2021, 1 day)
* Users will be able to create unlimited direct message to anyone in the db
* Users will have to type the name of the person 
* Users will be able to remove(delete) dm
* User will have a pre-made dm chat room with itself 
* Direct Messages will also have the same info icon as channels
* Direct Messages will be named after the username that was messaged to 
## 6. Teams or Multi-person DM (01/28/2021, 2 days)
* Multi-person DM 
  * Users will be able to create unlimited multi-person dm to anyone in the db
  * Users will have to type the name of people 
  * Users will be able to remove(delete) multi-person dm
  * Multi-person dm will also have the same info icon as channels
  * Multi-person dm will be named after the username that was messaged to 
  * Users cannot be added to a DM after it is created 
* Teams
  * Team authors are users who created Team
  * Team authors are able to add Users in the creation of the team. 
  * Users will not able to be added after a team is created
NOTE: I have tried to use the functionality for adding teammates but it was not possible so I do not know the difference between teams and Multiperson DM. I have also tried to research it but could not find any info....
## 7. Production READMe (01/28/2021)
### Bonus: Search Messages
* Search Bar will be placed on top of the site
* User will be able to search thru messages
  * User will input a word in the searchbar, when user presses enter, all the words that have been included in a message will pop up.
### Bonus: Notifications
* User will be notified in the tabs and next to the channels or messages when there is a @____ or a @username
### Bonus: HomePage
* Making a Slack Assistant chat box. This chat box will have pre-determined user-inputs_
### Bonus: LiveChat
* Users will be able to use reactions on each messages

### Questions: 
1. Will I be making workspaces for each user?