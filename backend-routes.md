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
+ `POST /api/channels` - create new direct chat (or channel if implemented later)

### `messages`
+ `POST /api/messages` - create new message in channel or direct chat

Note: Messages doesn't include a get or index route because all messages are viewed in channel show route.
