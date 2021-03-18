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
| profile_image_url       | string   |                   |
| channel_image_url       | string   |                  |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |
<br />

has_many :videos,
* foreign_key: :uploader_id,
* class_name: :Video

has_many :views,
* foreign_key: :viewer_id,
* class_name: :View

has_many :viewed_videos,
* through: :views,
* source: :video 

has_many :comments,
* foreign_key: :commenter_id,
* class_name: :Comment 

has_many :comment_replies,
* foreign_key: :commenter_id,
* class_name: :Comment 

has_many :likes,
* foreign_key: :liker_id,
* class_name: :Like

has_many :liked_videos,
* _insert correct thing about polymorphic associations here..._
* through: :likes,
* _source: :likeable_id? :likeable_type?_
* _as: :likeable?_

has_many :subscriptions,
  foreign_key: :subscriber_id,
  class_name: :Subscribe

has_many :subscribers,
  foreign_key: :subscribee_id,
  class_name: :Subscribe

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

belongs_to :user, 
* foreign_key: :uploader_id,
* class_name: :User 

has_many :views,
* foreign_key: :video_id, 
* class_name: :View

has_many :comments,
* foreign_key: :video_id, 
* class_name: :Comment

has_many :likes
* _insert correct thing about polymorphic associations here..._

## `views` :tv:
| `column name`        | `datatype` | `details`                        |
|:-------------------|:---------|:-------------------------------|
| id                 | bigint   | not null, primary key          |
| viewer_id          | integer  | not null, foreign key (users), indexed |
| video_id    | integer  | not null, foreign key (videos), indexed |
| created_at         | datetime | not null                       |
| updated_at         | datetime | not null                       |
<br />

belongs_to :user, 
* foreign_key: :viewer_id,
* class_name: :User 

belongs_to :video,  
* foreign_key: :video_id, 
* class_name: :Video  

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

belongs_to :user, 
* foreign_key: :commenter_id,
* class_name: :User 

belongs_to :video,  
* foreign_key: :video_id, 
* class_name: :Video

## `likes` :thumbsup:
| `column name` | `datatype` | `details`                                                   |
|:------------|:---------|:----------------------------------------------------------|
| id          | bigint   | not null, primary key                                     |
| liker_id    | integer  | not null, foreign key (users), indexed                            |
| likeable_id    | integer  | not null, foreign key (videos, comments) |
| likeable_type    | string  | not null, foreign key (videos, comments) |
| created_at  | datetime | not null                                                  |
| updated_at  | datetime | not null                                                  |
<br />

belongs_to :likeable
* _insert correct thing about polymorphic associations here..._
* polymorphic: true?
  
## `subscribes` :ballot_box_with_check:
| `column name`       | `datatype` | `details`                                                        |
|:------------------|:---------|:---------------------------------------------------------------|
| id                | bigint   | not null, primary key                                          |
| subscriber_id     | integer  | not null, foreign key (users), indexed                                 |
| subscribee_id     | integer  | not null, foreign key (users), nested index with subscriber_id, unique |
| created_at        | datetime | not null                                                       |
| updated_at        | datetime | not null                                                       |
<br />

belongs_to: subscriber
  foreign_key: :subscriber_id,
  class_name: :User

belongs_to: subscribee
  foreign_key: :subscribee_id,
  class_name: :User 
