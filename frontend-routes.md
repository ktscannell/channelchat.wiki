## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + (main component goes here)

The following routes are defined in `App`, and can only be accessed when nobody is logged in

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`

The following components are only rendered in `App` if there is a current user logged in

+ `NavBar`
+ `SideBar`
+ (sub component goes here)
+ `MessageForm`

The following routes, defined in `App`, will render components below `NavBar`, beside `SideBar`, and above `MessageForm`

+ `/channels/:channelId`
  + `ChannelShow`
+ `/directChats/:directChatId`
  + `DirectChatShow`

The following route, defined in `App`, will render a component by itself

+ `/directChats/new`
  + `DirectChatForm`