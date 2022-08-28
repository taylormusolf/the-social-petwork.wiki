## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed posts and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `posts`
+ `GET /api/posts` - returns relevant posts (filtered by `data`/`params`)
+ `GET /api/posts/:id` - returns post
+ `POST /api/posts` - creates a post
+ `PATCH /api/posts/:id` - edit a post
+ `DELETE /api/posts/:id` - remove a post

### `likes`
+ `POST /api/likes` - like a post
+ `DELETE /api/likes/:id` - unlike a post

Note: likes does not include a `GET` route because we will have these routes render the `api/posts/show.json.jbuilder` view. See [Sample State](sample-state). 