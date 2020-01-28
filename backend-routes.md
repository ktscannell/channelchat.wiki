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
+ `GET /api/channels/:id` - returns the channel title as well as all of the messages and users in the channel
+ `POST /api/direct_chats` - create new direct chat (or channel if implemented later)

### `messages`
+ `POST /api/channels/:channel_id/messages` - create new message in channel
+ `POST /api/direct_chats/:direct_chat_id/messages` - create new direct message

Note: Messages doesn't include a get route because all messages are viewed in channels.
