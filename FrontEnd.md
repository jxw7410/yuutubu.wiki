# Index
* Path: '/'
* Initial page, display an index of videos

# Channel
* Path: '/channels/:channel_id'
* Display a channel
* Is open to anyone, but auth is required for personal channel(s), and subscribing.


# Search
* Path: '/search/:params'
* Return a list of search results similar to what users input (join tables of exact, like, etc...)
* No auth required

# Watch
* Path: '/watch/:video_id'
* Where users can watch videos, and post comments, and their likes

