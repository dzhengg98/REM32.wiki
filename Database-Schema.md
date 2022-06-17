### `users`

|column name | data type | details |
|------------|-----------|---------|
| `id`       | id        | not null, primary key |
| `username` | string    | not null, indexed, unique |
| `email`    | string    | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- index on `username`, `email`, `session_token`
- foreign key: `has_many images`
- foreign key: `has_many likes`
- foreign key: `has_many followers`
- foreign key: `has_many comments`

### `images`

|column name | data type | details |
|------------|-----------|---------|
| `id`       | id        | not null, primary key |
| `uploader_id` | integer | not null, indexed, foreign key |
| `title` | string | not null |
| `description` | string | |
| `tags` | string | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- index on `uploader_id`
- foreign key: `has_many tags`
- `uploader_id` references `users`
- `belongs_to uploader`

### `likes`
|column name | data type | details |
|------------|-----------|---------|
| `id`       | id        | not null, primary key |
| `liker_id` | integer   | not null, indexed, foreign key |
| `image_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- index on `liker_id`, `photo_id`
- `liker_id` references `users`
- `image_id` references `images`
- `belongs_to liker`
- `belongs_to image`

### `follow`
|column name | data type | details |
|------------|-----------|---------|
| `id`       | id        | not null, primary key |
| `follower_id` | integer   | not null, indexed, foreign key |
| `followee_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- index on `follower_id`, `followee_id`
- `follower_id` references `users`
- `followee_id` references `users`
- `belongs_to followee`
- `has_many followers`

### `comments`
|column name | data type | details |
|------------|-----------|---------|
| `id`       | id        | not null, primary key |
| `image_id` | integer   | not null, indexed, foreign key |
| `commentor_id` | integer | not null, indexed, foreign key |
| `comment`  | string    | not null |

- index on `photo_id`, `commentor_id`
- `image_id` references `images`
- `commentor_id` references `users`
- `belongs to image`
- `belongs to commentor`