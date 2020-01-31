

entities: {

      users: {
            0: {
                id: 0,
                email: "elizabethqdang@gmail.com",
                username: "eqdang"
                },
            1: {
                id: 1,
                email: "johnlthorne@yahoo.com",
                username: "jthorne311",
                },
        },

        tracks: {
            0: {
                id: 0,
                title: "Some Song Title - Seven Lions",
                uploader_id: 5
                },
            1: {
                id: 1,
                title: "Godzilla - Eminem",
                uploader_id: 14,        
                },
            2: {
                id: 2,
                title: "Never Be Like You - Flume",
                uploader_id: 5
                },
            3: {
                id: 3,
                title: "Some Song Title - Glass Animals",
                uploader_id: 12
                },
        },

        comments: {
            0: {
                id: 0,
                author_id: 1,
                track_id: 0,
                body: "chill",
                },
            1: {
                id: 1,
                author_id: 6,
                track_id: 1,
                body: "no chill",
                },
            2: {
                id: 2,
                author_id: 6,
                track_id: 1,
                body: "medium chill",
                },
        },

        playlists: {
            0: {
                id: 0,
                title: "Turn Up ",
                curator_id: 4,
                track_ids:[...]
                },
            1: {
                id: 1,
                title: "Turn Down",
                curator_id: 13,
                track_ids:[...]
                },
        },

    ui: {
        loading: true / false,
  },

    errors: {
        login: ["Invalid username or password"],
        userForm: ["Email cannot be blank"]
  },

    session: { currentUserId: 7 }
}