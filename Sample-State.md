```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "jigglycode"
      }
      2: {
        id: 2,
        username: "tres_eggs"
      }
      3: {
        id: 3,
        username: "king ryan"
      }
      4: {
        id: 4,
        username: "sailnet"
      }
      5: {
        id: 5,
        username: "weeaBAE"
      }
    }
    servers: {
      4: {
        id: 4,
        name: "memes onwy",
        ownerId: 1
      }
      5: {
        id: 5,
        name: "ryan dreams of sushi",
        ownerId: 3
      }
    }
    messages: {
      12: { 
        id: 12,
        body: "i can't believe victoria ate 3 eggs at once !!",
        channelId: 3,
        authorId: 1
      }
      13: { 
        id: 13,
        body: "ONE DOES NOT SIMPLY CAGE RYAN 👌",
        channelId: 2,
        authorId: 5
      }
      14: {
        id: 14,
        body: "THE TIME IS LUNCH UWU",
        channelId: 5,
        authorId: 2
      }
    }
    channels: {
      1: {
        id: 1,
        name: "victoria eats eggs",
        serverId: 4
      }
      2: {
        id: 2,
        name: "omakases",
        serverId: 5
      }
      3: {
        id: 3,
        name: "gainz",
        serverId: 5
      }
      4: {
        id: 4,
        name: "no dweams, just mewemes",
        serverId: 4
      }
    }
    serverUsers: {
      6: {
        id: 6,
        serverId: 4,
        userId: 3
      }
      7: {
        id: 7,
        serverId: 5,
        userId: 4
      }
      8: {
        id: 8,
        serverId: 4,
        userId: 5
      }
    }
    channelUsers: {
      6: {
        id: 6,
        channelId: 4,
        userId: 3
      }
      7: {
        id: 7,
        channelId: 5,
        userId: 4
      }
      8: {
        id: 8,
        channelId: 4,
        userId: 5
      }
    }
    friends: {
      9: {
        id: 9,
        friendId1: 1,
        friendId2: 2
      }
      10: {
        id: 10,
        friendId1: 4,
        friendId2: 5
      }
    }
  }
  errors: {
    signup: ["Username cannot be blank", "Email cannot be blank", "Password length is too short (minimum 6)"]
    session: ["Incorrect Email and/or Password"],
    channel: ["Channel name cannot be blank", "Channel name has already been taken"],
    server: ["Server name cannot be blank"]
  }
  ui: {
    loading: true/false 
  }
  session: {
    currentUserId: 1
  }
}
```