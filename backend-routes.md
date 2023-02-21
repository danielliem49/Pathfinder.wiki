# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users` - returns a user's info
+ `PATCH /api/users` - edit a user's info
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
+ `GET /api/trails/:trails_id/reviews` - returns reviews for a trail

### `photos`
+ `GET /api/trails/:trails_id/photos` - returns photos for a trail