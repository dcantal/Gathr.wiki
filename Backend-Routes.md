# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `groups`
+ `GET /api/groups` - returns relevant groups (filtered by `data`/`params`)
+ `GET /api/groups/:id` - returns group
+ `POST /api/groups` - creates a group
+ `PATCH /api/groups/:id` - edit a group
+ `DELETE /api/groups/:id` - remove a group

### `memberships`
+ `POST /api/memberships` - creates a membership (user joins group)
+ `DELETE /api/memberships/:id` - removes a membership (user leaves group)

### `events`
+ `GET /api/events` - returns relevant events (filtered by `data`/`params`)
+ `GET /api/events/:id` - returns event
+ `POST /api/events` - creates an event
+ `PATCH /api/events/:id` - edit an event
+ `DELETE /api/events/:id` - remove an event

### `rsvps`
+ `POST /api/rsvps` - creates an rsvp (user rsvps to event)
+ `DELETE /api/rsvps/:id` - removes an rsvp (user cancels rsvp to event)