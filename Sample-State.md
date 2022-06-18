```js
{
    entities: {
        users: {
            0: {
                id: 0,
                username: "King the Ka"
            },
            1: {
                id: 1,
                username: "Ayce in Space"
            }
        },
        images: {
            0: {
                id: 0,
                title: "Kin Ka's Board games",
                description: "Kin Ka has many board games",
                uploaderId: 0,
                tags: ["games", "boardgames", "NY", "game_nights"],
                createdAt: "06-12-2022"
            },
            1: {
                id: 1,
                title: "Ayce's many hats",
                description: "Ayce has many hats",
                uploaderId: 1,
                tags: ["hats", "fashion", "cool", "LA"],
                createdAt: "06-12-2022"
            }
        },
        likes: {
              0:{
                  id: 0,
                  likerId: 0,
                  imageId: 0,
                },
              1: {
                id: 1,
                likerId: 1,
                imageId: 1,
              }
        },
        follows: {
            0: {
                id: 0,
                followerId: 0,
                followeeId: 1,
            },
            1: {
                id: 1,
                followerId: 1,
                followeeId: 0,
            }
        },
        comments: {
            0:{
                id: 0,
                imageId: 0,
                commentorId: 1,
                comment: "Nice board games!",
            },
            1: {
                id: 1,
                imageId: 1,
                commentorId: 0,
                comment: "Love the hats!",
            }
        }
    },
    session: {
        currentUserId: 19,
    },
    errors: {
        signIn: ["Invalid Signin"],
        signUp: ["Invalid password", "Invalid username"],
        images: ["Must select a image for upload"],
    }
    UI: {
        loading: true/false,
        modal: true/false,
    },
}
```