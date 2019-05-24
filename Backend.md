# User
* GET /api/users request user information, limited to name only
* POST /api/users create a new account

# Session
* POST /api/session create a new session
* DELETE /api/session delete a session

# Channels
* POST /api/channels/ create a new channel
* GET /api/channels/:channel get a specific channel
* GET /api/channels/ get all channels (this will userid as a param passed in from the front)
* DELETE /api/channels destroy a channel

# Videos
* POST - Work in progress, need to research Active Storage on blobs
* GET - Work in progress, ^^^
* DELETE - Delete a vid
* Edit - Edit something about the video, such as viewership?

# Comments
* POST /api/video/:video_id/comments create a new comment within a vid
* GET /api/video/:video_id/comments get all comments within a vid
* DELETE /api/video/:video_id/comments delete a comment

# Likes/Dislikes
* POST /api/video/:video_id/likes  user can like a video once 
* GET  /api/video/:video_id/likes  videos will need to fetch all count of all likes
* DELETE  /api/video/:video_id/likes user can unlike (not dislike)

# Views
* May not be require

# Subscription
* POST /api/subscription 
* DELETE /api/subscription
