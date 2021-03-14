## `users` :slightly_smiling_face:

| `column name`     | `datatype` | `details`                   |
|:----------------|:---------|:--------------------------|
| id              | bigint   | not null, primary key     |
| first_name      | string   | not null, indexed         |
| last_name       | string   | not null, indexed         |
| username        | string   | not null, indexed, unique |
| email           | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| session_token   | string   | not null, indexed, unique |
| profile_image_url       | string   | not null                  |
| channel_image_url       | string   | not null                  |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |
<br />

## `videos` :arrow_forward:
| `column name` | `datatype` | `details`                        |
|:------------|:---------|:-------------------------------|
| id          | bigint   | not null, primary key          |
| title       | string   | not null                       |
| description | string   | not null                       |
| uploader_id | integer  | not null, foreign key, indexed |
| video_url   | string   | not null                       |
| thumbnail_url   | string   | not null                       |
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |
<br />

## `views` :tv:
| `column name`        | `datatype` | `details`                        |
|:-------------------|:---------|:-------------------------------|
| id                 | bigint   | not null, primary key          |
| viewer_id          | integer  | not null, foreign key (users), indexed |
| viewed_video_id    | integer  | not null, foreign key (videos), indexed |
| created_at         | datetime | not null                       |
| updated_at         | datetime | not null                       |
<br />

## `comments` :speech_balloon:
| `column name`       | `datatype` | `details`                        |
|:------------------|:---------|:-------------------------------|
| id                | bigint   | not null, primary key          |
| body              | string   | not null                       |
| parent_comment_id | integer  | foreign key (comments), indexed           |
| commenter_id      | integer  | not null, foreign key (users), indexed |
| video_id          | integer  | not null, foreign key (video), indexed |
| created_at        | datetime | not null                       |
| updated_at        | datetime | not null                       |
<br />

## `video_likes` :thumbsup:
| `column name` | `datatype` | `details`                                                   |
|:------------|:---------|:----------------------------------------------------------|
| id          | bigint   | not null, primary key                                     |
| liker_id    | integer  | not null, foreign key (users), indexed                            |
| video_id    | integer  | not null, foreign key (videos), nested index with liker_id, unique |
| created_at  | datetime | not null                                                  |
| updated_at  | datetime | not null                                                  |
<br />

## `comment_likes` :thumbsup:
| `column name` | `datatype` | `details`                                                   |
| :---------- |:---------|:----------------------------------------------------------|
| id          | bigint   | not null, primary key                                     |
| liker_id    | integer  | not null, foreign key (users), indexed                            |
| comment_id  | integer  | not null, foreign key (comments), nested index with liker_id, unique |
| created_at  | datetime | not null                                                  |
| updated_at  | datetime | not null                                                  |  
<br />
  
## `subscribes` :ballot_box_with_check:
| `column name`       | `datatype` | `details`                                                        |
|:------------------|:---------|:---------------------------------------------------------------|
| id                | bigint   | not null, primary key                                          |
| subscriber_id     | integer  | not null, foreign key (users), indexed                                 |
| subscribee_id     | integer  | not null, foreign key (users), nested index with subscriber_id, unique |
| created_at        | datetime | not null                                                       |
| updated_at        | datetime | not null                                                       |