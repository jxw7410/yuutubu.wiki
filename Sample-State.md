    {
        entities: {
            users:{
                1: {
                    id: 1,
                    username: 'cheese',
                    email: 'cheese@aoe2.com',
                    channel_id: 26
                },

                2: {
                    id: 2,
                    username: 'steak',
                    email: 'steak@aoe2.com'
                    channel_id: 27
                },

                3: {
                    id: 3
                    username: 'jimmy',
                    email: 'jimmy@aoe2.com'
                    channel_id: 28
                }
            }

            channels:{
                1: {
                    id: 1,
                    name: 'firstlol',
                    user_id: 2,
                    video_ids: [1, 2, 3, 4]
                }

                2: {
                    id: 2,
                    name: 'firstchannelsucks',
                    user_id: 1,    
                    video_ids: [5, 6, 7, 8]
                }

                3: {
                    id: 3,
                    name: 'NoSwearingInMyAnimeChannel',
                    user_id: 1,
                    video_ids: [9 , 10, 11, 12]        
                }
            }

            videos:{
                1: {
                    id: 1,
                    title: "Oh? You're approaching me?",
                    description: "JOJO!"
                    user_id: 1,
                    channel_id: 3,
                    created_at: "Jan 1 0000",
                    duration: 30,
                    likeCount: 0,
                    dislikeCount: 0,
                    videoUrl: "/",
                    views: 0
                }


                3: {
                    id: 3,
                    title: 'Splatoon: I wish squids were real',
                    description: "Splatoon is love! Splatoon is life!"
                    user_id: 2,
                    channel_id: 1,
                    created_at: "Jan 1 0000",
                    duration: 30,
                    likeCount: 0,
                    dislikeCount: 0,
                    videoUrl: "/",
                    views: 0
                }
            }

           video_posts: {
                1: {
                    id : 1,
                    user_id: 3,
                    video_id: 1,
                    user: "some name",
                    description: "I can't beat the s*** out of you without getting close",
                    created_at: 'May 05 2005",
                },

                2:{
                    id: 2,
                    user_id: 3,
                    video_id: 3,
                    user: "some name",
                    description: "ZA WARUDO",
                    created_at: 'May 05 2005",
                }
            }
             
              like: {
                  id: 1,
                  category: "LIKES",
                },

              subscriptions: {
                  channel_id: [1 , 2]
              }
        },
    
        errors: [],
        
        scrollingPaginationOffset: 0,
        
        session: {
            id: 1,
            email: "Some email",
            username: "Also your channelname actually",
            channel_id: 1
        }
       ui: {
          modal: null 
       }
  }