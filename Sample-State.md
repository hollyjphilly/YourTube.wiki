```json
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: "John",
                lastName: "Doe",
                username: "BananasaurusRex",
                profileImage: "https://image.image.com/12345.png",
                channelImage: "https://image.image.com/678910.png"
            },
            //...
        },
        videos: {
            15: {
                id: 15,
                title: "Cat Fails",
                description: "Watch my cat defy gravity!",
                uploaderId: 1,
                movieFile: "https://www.videohost.com/12345.mp4",
                thumbnail: "https://image.image.com/2345867.jpg",
                viewsCount: 23,
                published: "4 hours ago",
                likesCount: 14,
                comments: {
                             1: { // comment object },
                             2: { // comment object },
                             // ...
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
        session: ["Password too short"],
        uploadForm: ["Title cannot be blank"]
    },
    session: { currentUserId: 1 }
}
```