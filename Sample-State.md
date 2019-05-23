    {
        entities: {
            users:{
                1: {
                    id: 1,
                    username: 'cheese',
                    email: 'cheese@aoe2.com'
                },

                2: {
                    id: 2,
                    username: 'steak',
                    email: 'steak@aoe2.com'
                },

                3: {
                    id: 3
                    username: 'jimmy',
                    email: 'jimmy@aoe2.com'
                }
            }

            channels:{
                1: {
                    id: 1,
                    name: 'firstlol',
                    user_id: 2,
                }

                2: {
                    id: 2,
                    name: 'firstchannelsucks',
                    user_id: 1,    
                }

                3: {
                    id: 3,
                    name: 'NoSwearingInMyAnimeChannel',
                    user_id: 1,        
                }
            }

            videos:{
                1: {
                    id: 1,
                    name: "Oh? You're approaching me?",
                    user_id: 1,
                    channel_id: 3,
                }

                2: {
                    id: 2,
                    name: '',
                    user_id: 1,
                    channel_id: 3,
                }

                3: {
                    id: 3,
                    name: 'Splatoon: I wish squids were real',
                    user_id: 2,
                    channel_id: 1
                }
            }

            comments: {
                1: {
                    id : 1,
                    body: "I can't beat the s*** out of you without getting close",
                    user_id: 3,
                    video_id: 1

                },

                2:{
                    id: 2,
                    body: "Well, don't i have some news for you",
                    user_id: 3,
                    video_id: 3
                }
            }
        },

        likes: {
            video_id: 1,
            count: 2,
        },

        dislikes: {
            video_id: 1,
            count: 2,            
        },

        subscribers: {
            count: 2
        }

        subscriptions: {
            channel_id: [1 , 2]
        }
    
        views{
            count: 1
        }

    }