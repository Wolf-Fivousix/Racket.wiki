````javascript
{

  entities: {
    users: {
      1: {
        id: 1,
        username: "Wolf",
        password_digest: "T7*nak%01@751n!R",
        session_token: "1218fdb2af20a882d7d78850d9633a9c2e1d1ae5",
        friends_ids: [2, 6, 18, 92, 261],
        servers_ids: [3, 27, 28],
      },

      3: {
        id: 1,
        username: "Diego",
        password_digest: "PV$!G&h!%nna!4Ga1",
        session_token: "87ag1879gjq81h81aaguig1gi151a1",
        friends_ids: [1, 6, 2, 4, 10],
        servers_ids: [3, 10, 15, 36, 90, 201],
      },

      6: {
        id: 1,
        username: "Lua",
        password_digest: "N!mVhab1Ph1v225q",
        session_token: "19man18n71a-29gmwh174fjs0r947w",
        friends_ids: [3, 8, 15, 29, 102],
        servers_ids: [5, 10, 18],
      },
    },

    servers: {
      1: {
        id: 1,
        owner: 1,
        name: "My Own Server =D",
        channels: [1, 2, 5,]
      },

      2: {
        id: 2,
        owner: 298,
        name: "Overwatch",
        channels: [3, 6, 9]
      },

      3: {
        id: 3,
        owner: 3,
        name: "Racket Team",
        channels: [4, 7]
      },
    },

    channels: {
      1: {
        id: 1,
        title: "General",
        server_id: 1,
        messages_ids: [1]
      },

      2: {
        id: 2,
        title: "Free Chat Channel",
        server_id: 2,
        messages_ids: [2, 3, 4, 6, 10, 23, 24, 27, 30, 33]
      },

      3: {
        id: 3,
        title: "PvP strategy",
        server_id: 2,
        messages_ids: [7, 8, 9, 12, 13, 14]
      }
    },

    messages: {
      1: {
        id: 1,
        author: 1,
        text: "This is my first message! Hello Racket World! =)"
      },

      2: {
        id: 2,
        author: 3,
        text: "This server is Overwatch, go back to your Fallout 76 server!"
      },

      6: {
        id: 6,
        author: 3,
        text: "Hey Folks, who's up for some PvP tonight?"
      },

      10: {
        id: 10,
        author: 1,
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