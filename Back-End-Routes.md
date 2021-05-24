## HTML

* `GET /StaticPagesController#root` home page

## API Endpoints

### `session`
* `POST /api/session` log in user
* `DELETE /api/session` log out user

### `users`
* `GET /api/users` fetch all users
* `GET /api/users/:id` fetch one user
* `POST /api/users` create new user

* `PATCH /api/users` (bonus) edit user
* `DELETE /api/users/:id` (bonus) delete user

### `videos`
* `GET /api/videos/` fetch all videos
* `GET /api/videos/:id` fetch one video
* `POST /api/videos/` create new video
* `DELETE /api/videos/:id` delete video

### `views`
* `GET /api/views/` fetch views

### `comments`
* `POST /api/videos/:video_id/comments` create new comment
* `DELETE /api/comments/:id` delete comment

### `video_likes`
* `POST /api/videos/:video_id/likes` create video like
* `DELETE /api/video_likes/:id` delete video like

### `comment_likes`
* `POST /api/comments/:id/likes` create comment like
* `DELETE /api/comment_likes/:id` delete comment like

### `subscribes`
* `POST /api/users/:id/subscribes` create subscribe
* `DELETE /api/subscribes/:id` delete subscribe