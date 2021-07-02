> # Sample State
> ***
> ```json
{
    entities:{
        users: {
            1: {
                id: 1,
                email: 'email@email.com',
            }
        },
        profiles: {
            1: {
                id: 1,
                user_id: 1,
                name: 'janet',
            }
        },
        media: {
            1: {
                id: 1,
                name: 'fast and the furious',
                type: 'movie',
                genre_id: 1,
                info: 'movie about street racers trying to make their way in the world'
            }
        },
        playback_locations: {
            1: {
                id: 1,
                profile_id: 1,
                media_id: 1,
                current_location: 245,
                updated_at: '202107021555'
            }
        },
        lists: {
            1: {
                id: 1,
                profile_id: 1,
                media_id: 1
            }
        },
        genres: {
            1: {
                id: 1,
                name: 'action'
            }
        }

    },
    ui:{
        loading: false
    },
    errors: {
        session: {}
    },
    session: {
        current_user: 5
    }
}
```