```js
{
  entities: {
    channels: {
      1: {
        id: 1,
        title: "general",
        memberIds: [1, 2],
        messageIds: []
      },
      2: {
        id: 2,
        title: "random",
        memberIds: [1, 2, 3],
        messageIds: [3]
      }
    },
    direct_chats: {
      1: {
        id: 1,
        memberIds: [1, 2],
        messageIds: [1, 2]
      },
      2: {
        id: 2,
        memberIds: [3],
        messageIds: []
      }
    },
    messages: {
      1: {
        id: 1,
        authorId: 1,
        channelId: null,
        directChatId: 1,
        body: "PIDERMAN????????"
      },
      2: {
        id: 2,
        authorId: 2,
        channelId: null,
        directChatId: 2,
        body: "BAMAN????????"
      },
      3: {
        id: 3,
        authorId: 3,
        channelId: 2,
        directChatId: null,
        body: "I will bite your finger."
      }
    },
    users: {
      1: {
        id: 1,
        username: "baman",
        channelIds: [1, 2],
        directChatIds: [1]        
      },
      2: {
        id: 2,
        username: "piderman",
        channelIds: [1, 2],
        directChatIds: [1]
      }
      3: {
        id: 3,
        username: "charlie",
        channelIds: [2],
        directChatIds: [2]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Incorrect username/password combination"],
    messageForm: ["Message body cannot be blank"],
    channelForm: ["Channel title cannot be blank"],
    directChatForm: ["Please choose at least one person to message"]
  },
  session: { currentUserId: 1 }
}
```