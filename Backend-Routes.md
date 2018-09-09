# HTML
* 'GET' - /StaticPagesController#root

# Users
* 'GET' - api/users/:id      (show)
* 'POST' - api/users/


# Session
* 'GET' - api/session    (The current active session (The news feed) ?????)
* 'POST' - api/session
* 'DELETE' - api/session

# Friends
* 'GET' - api/users/:id/friends    (the list of a user's friends)

# Comments
* 'POST' - api/users/:id/comments   (making a comment on another person's wall)
* 'POST' - api/comments/:id     (making a comment in reply to another comment)
* 'DELETE' - api/comments/:id

# Posts
* 'GET' -/api/posts (one's own wall)
