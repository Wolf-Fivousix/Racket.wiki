````javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Wolf",
      },

      3: {
        id: 1,
        username: "Diego",
      },

      6: {
        id: 1,
        username: "Lua",
      },
    },

    servers: {
      1: {
        id: 1,
        ownerId: 1,
        name: "My Own Server =D",
        channels: [1, 2, 5]
      },

      2: {
        id: 2,
        ownerId: 298,
        name: "Overwatch",
        channels: [3, 6, 9]
      },

      3: {
        id: 3,
        ownerId: 3,
        name: "Racket Team",
        channels: [4, 7]
      },
    },

    serverMembers: {
      1: {
        id: 1,
        serverId: 1,
        userId: 1
      },

      2: {
        id: 2,
        serverId: 1,
        userId: 3
      },

      3: {
        id: 3,
        serverId: 3,
        userId: 4
      },
    }

    channels: {
      1: {
        id: 1,
        title: "General",
        serverId: 1
      },

      2: {
        id: 2,
        title: "Free Chat Channel",
        serverId: 2
      },

      3: {
        id: 3,
        title: "PvP strategy",
        serverId: 2
      }
    },

    messages: {
      1: {
        id: 1,
        authorId: 1,
        channelId: 1,
        text: "This is my first message! Hello Racket World! =)"
      },

      2: {
        id: 2,
        authorId: 3,
        channelId: 4,
        text: "This server is Overwatch, go back to your Fallout 76 server!"
      },

      6: {
        id: 6,
        authorId: 3,
        channelId: 6,
        text: "Hey Folks, who's up for some PvP tonight?"
      },

      10: {
        id: 10,
        authorId: 1,
        channelId: 12,
        text: "This Racket Server will hold all our projects conversation! How awesome is that?"
      }
    }
  },

  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    serverForm: ["Server name cannot be blank"],
  },

  session: {
    currentUserId: 25
  }
}
````