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
* through: :likes,
* source: :likeable,
* source_type: :Video 

has_many :subscriptions,
* foreign_key: :subscriber_id,
* class_name: :Subscribe

has_many :subscribers,
* foreign_key: :subscribee_id,
* class_name: :Subscribe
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

belongs_to :user, 
* foreign_key: :uploader_id,
* class_name: :User 

has_many :views,
* foreign_key: :video_id, 
* class_name: :View

has_many :comments,
* foreign_key: :video_id, 
* class_name: :Comment

has_many :likes,
* :as => :likeable
<br />

## `views` :tv:
| `column name`        | `datatype` | `details`                        |
|:-------------------|:---------|:-------------------------------|
| id                 | bigint   | not null, primary key          |
| viewer_id          | integer  | not null, foreign key (users), indexed |
| video_id    | integer  | not null, foreign key (videos), indexed |
| created_at         | datetime | not null                       |
| updated_at         | datetime | not null                       |

belongs_to :user, 
* foreign_key: :viewer_id,
* class_name: :User 

belongs_to :video,  
* foreign_key: :video_id, 
* class_name: :Video  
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

belongs_to :commenter, 
* foreign_key: :commenter_id,
* class_name: :User 

belongs_to :video,  
* foreign_key: :video_id, 
* class_name: :Video 

belongs_to :parent_comment,
* foreign_key: :parent_comment_id,
* class_name: :Comment,
* optional: true

has_many :replies,
* foreign_key: :parent_comment_id,
* class_name: :Comment

has_one :parent_commenter,
* through: :parent_comment,
* source: :commenter

has_many :likes,
* :as => :likeable
<br />

## `likes` :thumbsup:
| `column name` | `datatype` | `details`                                                   |
|:------------|:---------|:----------------------------------------------------------|
| id          | bigint   | not null, primary key                                     |
| liker_id    | integer  | not null, foreign key (users), indexed                            |
| likeable_id    | integer  | not null, foreign key (videos, comments) |
| likeable_type    | string  | not null, foreign key (videos, comments) |
| created_at  | datetime | not null                                                  |
| updated_at  | datetime | not null                                                  |

belongs_to :user, 
* foreign_key: :liker_id,
* class_name: :User 

belongs_to :likeable
* polymorphic: true
<br />
  
## `subscribes` :ballot_box_with_check:
| `column name`       | `datatype` | `details`                                                        |
|:------------------|:---------|:---------------------------------------------------------------|
| id                | bigint   | not null, primary key                                          |
| subscriber_id     | integer  | not null, foreign key (users), indexed                                 |
| subscribee_id     | integer  | not null, foreign key (users), nested index with subscriber_id, unique |
| created_at        | datetime | not null                                                       |
| updated_at        | datetime | not null                                                       |

belongs_to: subscriber
* foreign_key: :subscriber_id,
* class_name: :User

belongs_to: subscribee
* foreign_key: :subscribee_id,
* class_name: :User 
