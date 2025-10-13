## User story: As a user, I can Upload my photos and have them tied to a location.

The database is a separate application from the app, currently, it is locally hosted and the URL must be specific. This will be changed at some point.

The user can log in if their credentials exist within the database. The password is safely stored using a salt hash, the username is a string with a max length of 25. 

Posts are stored on the database with their attributes. Each post has the following attributes, 'user': the person who posted it, 'location': the geographical location specified when the post was created, 'id': the post id, currently just an automatically incrementing integer, 'datapath': where the post is stored, 'posttype': an integer representing the 'type' of post, currently irrelevant, but added for futureproofing, 'visibility': is the post visible to all users.

### TODO:
The functionality for uploading posts exists, but is currently not implemented -- waiting on frontend. 

The functionality for registering a user exists, but is currently not implemented -- waiting on frontend. 



 