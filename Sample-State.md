```json
{
    entities: {
        users: {
            1: {
                id: 1,
                first_name: "John",
                last_name: "Doe",
                username: "BananasaurusRex",
                profile_image_url: "https://image.image.com/12345.png",
                channel_image_url: "https://image.image.com/678910.png"
            },
            //...
        },
        videos: {
            15: {
                id: 15,
                title: "Cat Fails",
                description: "Watch my cat defy gravity!",
                uploader_id: 1,
                video_url: "https://www.videohost.com/12345.mp4",
                thumbnail_url: "https://image.image.com/2345867.jpg"
            },
            //...
        },
        views: {
            213: {
                id: 213,
                viewer_id: 1,
                viewed_video_id: 15
            },
            214: {
                id: 214,
                    viewer_id: 2,
                        viewed_video_id: 15
            },
            //...
        },
        comments: {
            1: {
                id: 1,
                body: "haha, what a silly cat",
                parent_comment_id: null,
                commenter_id: 2,
                video_id: 15
            },
            2: {
                id: 2,
                    body: "I know, right!",
                        parent_comment_id: 1,
                            commenter_id: 1,
                                video_id: 15
            },
            //...
        },
        video_likes: {
            1: {
                id: 1,
                liker_id: 2,
                video_id: 15
            },
            //...
        },
        comment_likes: {
            1: {
                id: 1,
                liker_id: 1,
                comment_id: 1
            }
        },
        subscribes: {
            1: {
                id: 1,
                subscriber_id: 2,
                subscribee_id: 1
            }
        }
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        signup: ["Password too short"],
        login: ["Invalid credentials"],
        uploadForm: ["Title cannot be blank"]
    },
    session: { currentUserId: 1 }
}
```