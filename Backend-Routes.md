# Backend Routes

## HTML
- `GET /` - `StaticPagesController#root`

## API Endpoints
`USERS`
- `GET /api/users/:id` - homepage
- `POST /api/users` - create user

`SESSION`
- `POST /api/session` - logs in user
- `DELETE api/session` - log out

`IMAGES`
- `GET /api/images/:id` - shows the image
- `POST /api/images` - uploads new image
- `PATCH /api/images/:id` - allows editing the image title, description, etc
- `DELETE /api/images/:id` - deletes the image

`LIKES`
- `POST /api/likes` - likes an image
- `DELETE /api/likes/:id` - removes the like on the image

`FOLLOW`
- `POST /api/follows` - follows a user
- `DELETE /api/follows/:id` - removes the follow

`COMMENTS`
- `POST /api/comments` - adds a comment
- `PATCH /api/comments/:id` - edits a comment
- `DELETE /api/comments/:id` - deletes a comment
