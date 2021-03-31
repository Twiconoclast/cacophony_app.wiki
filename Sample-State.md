```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Moe"
            },
            2: {
                id: 2,
                username: "Larry"
            },
            3: {
                id: 3,
                username: "Curly"
            }
        },
        servers: {
            1: {
                id: 1,
                serverName: "Stooge Chat",
                ownerId: 1,
                private: false
            },
            2: {
                id: 2,
                serverName: "DM Curly-Larry",
                ownerId: 3,
                private: true
            }
        },
        channels: {
            1: {
                id: 1,
                channelName: "general",
                ownerId: 1,
                serverId: 1
            },
            2: {
                id: 2,
                channelName: "Philosopy of Physical Farce",
                ownerId: 3,
                serverId: 1
            },
            3: {
                id: 3,
                channelName: "DM Curly-Larry",
                ownerId: 3,
                serverId: 2
            }
        },
        messages: {
            1: {
                id: 1,
                body: "Hey, you lamebrains, what's the big idea here?!",
                authorId: 1,
                channelId: 1
            },
            2: {
                id: 2,
                body: "I didn't wanna say yes, but I couldn't say no.",
                authorId: 2,
                channelId: 1
            },
            3: {
                id: 3,
                body: "Nyuk Nyuk Nyuk!",
                authorId: 3,
                channelId: 2
            },
            4: {
                id: 4,
                body: "Oh, a wise guy, eh?",
                authorId: 1,
                channelId: 2
            },
            5: {
                id: 5,
                body: "Poifect!",
                authorId: 3,
                channelId: 3
            },
            6: {
                id: 6,
                body: "This is a nice place. It reminds me of the reform school.",
                authorId: 2,
                channelId: 3
            }
        },
        serverMemberships: {
            1: {
                id: 1,
                serverId: 1,
                memberId: 1
            },
            2: {
                id: 2,
                serverId: 1,
                memberId: 2
            },
            3: {
                id: 3,
                serverId: 1,
                memberId: 3
            },
            4: {
                id: 4,
                serverId: 2,
                memberId: 2
            },
            5: {
                id: 5,
                serverId: 2,
                memberId: 3
            },
        }
    },
    session: {
        currentUserId: 1
    },
    errors: {
        login: ["Invalid credentials"],
        userForm: ["Username cannot be blank"],
        serverForm: ["Name cannot be blank"],
        channelForm: ["Name cannot be blank"],
        messageForm: ["Body cannot be blank"]
    }
}
```