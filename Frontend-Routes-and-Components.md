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
    - ServerContainer
      - ServerIcon
      - ServerDetails
- /servers/:serverId
  - ChannelsIndex
  - ServerDetail
- /servers/new
  - ServerForm
- /servers/:serverId/edit
  - ServerForm
***
- /channels/:channelId
  - ChannelDetail
- /channels/new
  - ChannelForm
- /channels/:channelId/edit
  - ChannelForm
***
- /messages
  - MessagesIndex
- /messages/new
  - MessageForm
- /messages/:messageId/edit
  - MessageForm
