Components

- Root
  - App
  - Sidebar
  - MainComponents

The following routes, defined in App, will render components after Sidebar
- /
  - Homepage
    - AllServers
- /login
  - LoginForm
- /register
  - LoginForm
***
- /servers
  - ServersIndex
- /servers/:serverId
  - ChannelsIndex
  - ServerDetail
- /servers/new
  - ServerForm
- /servers/edit
  - ServerForm
***
- /channels/:channelId
  - ChannelDetail
- /channels/new
  - ChannelForm
- /channels/edit
  - ChannelForm
***
- /messages
  - MessagesIndex
- /messages/new
  - MessageForm
- /messages/:messageId/edit
  - MessageForm
