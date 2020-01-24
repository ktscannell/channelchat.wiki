# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - this gets a list of users so the current user can choose who to send a direct message to.
+ `POST /api/users` sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `channels`
+ `GET /api/channels` - returns a list of all channels
+ `GET /api/channels/:id` - returns the channel title as well as all of the messages (and users?) in the channel

### `direct_chats`
+ `GET /api/users/:user_id/direct_chats` - returns a list of all the direct chats that the current user has created, as well as the names of the other users that are in those direct chats.
+ `GET /api/direct_chats/:id` - returns direct chat, including names of all users involved as well as all messages
+ `POST /api/direct_chats` - create new direct chat

### `messages`
+ `POST /api/channels/:channel_id/messages` - create new message in channel
+ `POST /api/direct_chats/:direct_chat_id/messages` - create new direct message

Note: Messages doesn't include a get route because all messages are viewed in channels or direct chats.


Question: Which implementations are best suited for mvp?

### `channels`
1. All users are in all channels. Users can't create new channels or choose which channels to join.
2. Users can choose which channels to join. Users can't create new channels.
3. Users can choose which channels to join, and create new channels.

### `Messages`
+ Do I need to include editing and deleting messages?

### `Direct chats`
+ Do I need to allow editing of direct chats to change which users are involved?
+ Do I need to allow deleting of direct chats?