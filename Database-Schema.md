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

### `likes`
|column name | data type | details |
|------------|-----------|---------|
| `id`       | id        | not null, primary key |
| `liker_id` | integer   | not null, indexed, foreign key |
| `photo_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

### `follow`
|column name | data type | details |
|------------|-----------|---------|
| `id`       | id        | not null, primary key |
| `follower_id` | integer   | not null, indexed, foreign key |
| `followee_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

### `comments`
|column name | data type | details |
|------------|-----------|---------|
| `id`       | id        | not null, primary key |
| `photo_id` | integer   | not null, indexed, foreign key |
| `commentor_id` | integer | not null, indexed, foreign key |
| `comment`  | string    | not null |