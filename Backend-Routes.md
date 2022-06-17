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
- `GET /api/images/:id`
- `POST /api/images`
- `PATCH /api/images/:id`
- `DELETE /api/images/:id`

`LIKES`
- `POST /api/likes`
- `DELETE /api/likes/:id`

`FOLLOW`
- `POST /api/follows`
- `DELETE /api/follows/:id`

`COMMENTS`
- `POST /api/comments`
- 'PATCH /api/comments/:id`
- `DELETE /api/comments/:id`
