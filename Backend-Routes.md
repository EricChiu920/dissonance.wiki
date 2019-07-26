# Backend Routes

### HTML
***
 - `GET '/'` `StaticPagesController#root`

### API Endpoints
***

### `users`
 - `GET '/api/users/:id'` `Api::UsersController#Show`
 - `POST '/api/users'` `Api::UsersController#Create`

### `session`
 - `POST '/api/session'` `Api::SessionsController#Create`
 - `DELETE '/api/session'` `Api:SessionsController#Destroy`

### `servers`
 - `GET '/api/servers'` `Api::ServersController#Index`
 - `GET /api/users/:id/servers` `Api::ServersController#UserServers`
    - (Gets all servers the user has joined)
 - `GET '/api/servers/:id'` `Api::ServersController#Show`  
   - (Gets channels that the server has too)
 - `POST '/api/servers'` `Api::ServersController#Create`
 - `PATCH '/api/servers/:id` `Api::ServersController#Update`
 - `DELETE '/api/servers/:id'` `Api::ServersController#Destroy`

### `channels`
 - `GET '/api/channels/:id'` `Api::ChannelsController#Show`  
    - (Gets all messages for the channel)
 - `POST '/api/channels'` `Api::ChannelsController#Create`
 - `PATCH '/api/channels/:id` `Api::ChannelsController#Update`
 - `DELETE '/api/channels/:id'` `Api::ChannelsController#Destroy`

### `messages`
- `POST '/api/messages'` `Api::MessagesController#Create`
- `PATCH '/api/messages/:id` `Api::MessagesController#Update`
- `DELETE '/api/messages/:id'` `Api::MessagesController#Destroy`