## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `Header`
      + `Masthead`
      + `Greeting`
    + (main component goes here)

The following routes are defined in `App`, and can only be accessed when nobody is logged in

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`

The following components are only rendered in `App` if there is a current user logged in

+ `/channels/`
   + `Sidebar`
   + `/channels/:channelId`
	 	 + `ChannelShow`
   + `MessageForm`
+ `/direct`
  + `DirectChatForm`

+ Note: viewing a direct chat room is functionally the same as viewing a channel. 
Direct chat rooms are stored as channels with null titles.

The following components are rendered in `Channel`
