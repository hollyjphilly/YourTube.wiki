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
                thumbnail_url: "https://image.image.com/2345867.jpg",
                viewsCount: 23,
                views: {
                          1: { // view object }
                       },
                likesCount: 14,
                likes: {
                          1: { // like object }
                       },
                recentcommentIds: [ 1, 2, 7, 9, ], // takes (up to) the 25 most recent comment ids
                recentcomments: {
                                   1: { // comment object }
                                },
            },
            //...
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