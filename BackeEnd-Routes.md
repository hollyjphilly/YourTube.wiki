## HTML

* `GET /StaticPagesController#root`

## API Endpoints

### `session`
* `POST /api/session` 
* `DELETE /api/session`

### `users`
* `GET /api/users`
* `GET /api/users/:id`
* `POST /api/users` 
* `DELETE /api/users/:id`

### `videos`
* `GET /api/videos/`
* `GET /api/videos/:id`
* `POST /api/videos/`
* `DELETE /api/videos/:id`

### `views`
* `GET /api/views/`

### `comments`
* `POST /api/videos/:video_id/comments`
* `DELETE /api/comments/:id`

### `video_likes`
* `POST /api/videos/:video_id/likes`
* `DELETE /api/video_likes/:id`

### `comment_likes`
* `POST /api/comments/:id/likes`
* `DELETE /api/comment_likes/:id`

### `subscribes`
* `POST /api/users/:id/subscribes`
* `DELETE /api/subscribes/:id`