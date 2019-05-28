# Organization of Components:
* App
  * Navbars (top and side)
  * Main Components
  * Footers


# Auth
* Path: '/login' or '/signup'
* Login/Sign Up pages
* SessionForm

# Index
* Path: '/'
* Initial page, display an index of videos
* Items to be rendered here
  * Subscribe
  * Side-Nav-1
  * ChannelsIndex
     * VideoIndex
        * VideoItem
# Channel
* Path: '/channels/:channel_id'
* Display a channel
* Is open to anyone, but auth is required for personal channel(s), and subscribing.
* Items to be rendered here
  * Side-Nav-1
  * Subscribe
  * VideoIndex
    * VideoItem

# Search
* Path: '/search/:params'
* Return a list of search results similar to what users input (join tables of exact, like, etc...)
* No auth required
* Items to be rendered here
  * Side-Nav-2
  * VideoIndex
       * VideoItem

# Watch
* Path: '/watch/:video_id'
* Where users can watch videos, and post comments, and their likes
  * Side-nav-2
  * VideoIndex
  * CommentsIndex
     * CommentItem
