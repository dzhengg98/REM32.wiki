# Backend Routes

## HTML
- `GET /` - `StaticPagesController#root`

## API Endpoints
### `USERS`
- `GET /api/users/:id` - homepage and user information
- `POST /api/users` - create user

### `SESSION`
- `POST /api/session` - log in
- `DELETE api/session` - log out

### `IMAGES`
- `GET /api/images` - shows the latest image posts
- `GET /api/images/:id` - shows the image being posted
- `POST /api/images` - creates new image post
- `PATCH /api/images/:id` - edit a image post
- `DELETE /api/images/:id` - deletes a image post

### `FOLLOW`
- `POST /api/follows` - follows a user
- `DELETE /api/follows/:id` - removes the follow

### `LIKES`
- `POST /api/likes` - likes an image
- `DELETE /api/likes/:id` - removes the like on the image

### `COMMENTS`
- `POST /api/comments` - adds a comment
- `PATCH /api/comments/:id` - edits a comment
- `DELETE /api/comments/:id` - deletes a comment
