```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: Mark53,
        email: mark53@gmail.com,
        messages: [1, 4, 8],
        createdServers: [1, 2, 8],
        joinedServers: [1, 2, 3, 8],
      },
      5: {
        id: 5,
        username: guest,
        email: guest@example.com,
        messages: [20, 21, 22, 23, 55, 57, 61],
        createdServers: [18],
        joinedServers: [1, 2, 5, 10],
      }
    },
    servers: {
      1: {
        name: 'gaming',
        owner_id: 1,
        users: [1, 2, 5, 10],
        channels: [1, 2,]
      },
      3: {
        name: 'music',
        owner_id: 2,
        users: [2, 4, 6, 7, 8],
        channels: [4, 7]
      },
    },
    channels: {
      1: {
        id: 1,
        name: 'pokemon',
        server_id: 1,
        messages: [1, 2, 4, 5],
      }
      2: {
        name: 'flappy bird',
        server_id: 1,
        messages: [3, 6, 9, 10],
      } 
    },
    messages: {
      1: {
        id: 1,
        body: 'How do I catch Pikachu?',
        author_id: 1,
        channel_id: 1,
      },
      2: {
        id: 2,
        body: 'I can't beat brock',
        author_id: 1,
        channel_id: 1,
      },
      3: {
        id: 3,
        body: 'Where do I play this game?',
        author_id: 5,
        channel_id: 2,
      },
      4: {
        id: 4,
        body: 'What's your favorite genre?',
        author_id: 7,
        channel_id: 4
      },
    },
  },
  errors: {
    login: ['Incorrect username/password'],
    server: ['Name can't be blank'],
    channel: ['Name can't be blank'],
    messages: ['Body can't be blank'],
  },
  session: { currentUserId: 1 }
}
```