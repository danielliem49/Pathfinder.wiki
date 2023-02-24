# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns a specific user's info
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `trails`
+ `GET /api/trails` - returns relevant trails (filtered by `data`/`params`)
+ `GET /api/trails/:id` - returns a trail

### `parks`
+ `GET /api/parks` - returns relevant trails (filtered by `data`/`params`)
+ `GET /api/parks/:id` - returns a trail

### `reviews`
+ `POST /api/reviews` - create review for a trail
+ `PUT /api/reviews/:id` - update review for a trail
+ `DELETE /api/reviews/:id` - delete review for a trail
