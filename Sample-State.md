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
            4: {
                id: 4,
                username: "Lucy"
            },
            5: {
                id: 5,
                username: "Ricky"
            }
        },
        servers: {
            1: {
                id: 1,
                serverName: "Classic TV Discussion",
                ownerId: 5,
                private: false
            },
            2: {
                id: 2,
                serverName: "Stooge Chat",
                ownerId: 1,
                private: false
            },
            3: {
                id: 3,
                serverName: "DM Lucy-Ricky",
                ownerId: 4,
                private: true
            }
        },
        channels: {
            1: {
                id: 1,
                channelName: "general",
                ownerId: 5,
                serverId: 1
            },
            2: {
                id: 2,
                channelName: "WandaVision",
                ownerId: 2,
                serverId: 1
            },
            3: {
                id: 3,
                channelName: "general",
                ownerId: 3,
                serverId: 2
            },
            4: {
                id: 4,
                channelName: "Philosopy of Physical Farce",
                ownerId: 1,
                serverId: 2
            },
            5: {
                id: 5,
                channelName: "DM Lucy-Ricky",
                ownerId: 4,
                serverId: 3
            }
        },
        messages: {
            1: {
                id: 1,
                body: "Now look, Lucy, we're not going to go over all this again. You cannot be in the show.",
                authorId: 5,
                channelId: 1
            },
            2: {
                id: 2,
                body: “He's put his foot down so many times, I feel like I'm married to a Cuban centipede.”,
                authorId: 4,
                channelId: 1
            },
            3: {
                id: 3,
                body: "Poifect!",
                authorId: 3,
                channelId: 2
            },
            4: {
                id: 4,
                body: "I didn't wanna say yes, but I couldn't say no.",
                authorId: 2,
                channelId: 2
            },
            5: {
                id: 5,
                body: "Hey, you lamebrains, what's the big idea here?!",
                authorId: 1,
                channelId: 3
            },
            6: {
                id: 6,
                body: "This is a nice place. It reminds me of the reform school.",
                authorId: 2,
                channelId: 3
            },
            7: {
                id: 7,
                body: "Nyuk Nyuk Nyuk!",
                authorId: 3,
                channelId: 4
            },
            8: {
                id: 8,
                body: "Oh, a wise guy, eh?",
                authorId: 1,
                channelId: 4
            },
            9: {
                id: 9,
                body: "Now, Mrs. Ricardo, if you don't mind, I think I am entitled to a little bit of an explanation of WHAT IS GOING ON HERE?",
                authorId: 5,
                channelId: 5
            },
            10: {
                id: 10,
                body: "... Waaaaaaahhhhhh",
                authorId: 4,
                channelId: 5
            }
        },
        serverMemberships: {
            1: {
                id: 1,
                serverId: 1,
                memberId: 5
            },
            2: {
                id: 2,
                serverId: 1,
                memberId: 4
            },
            3: {
                id: 3,
                serverId: 1,
                memberId: 3
            },
            4: {
                id: 4,
                serverId: 1,
                memberId: 2
            },
            5: {
                id: 5,
                serverId: 1,
                memberId: 1
            },
            6: {
                id: 6,
                serverId: 2,
                memberId: 1
            },
            7: {
                id: 7,
                serverId: 2,
                memberId: 2
            }
            7: {
                id: 7,
                serverId: 2,
                memberId: 3
            }
            8: {
                id: 8,
                serverId: 3,
                memberId: 4
            }
            9: {
                id: 9,
                serverId: 3,
                memberId: 5
            }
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