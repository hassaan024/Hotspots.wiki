## User story: As a user, I can Upload my photos and have them tied to a location.

### Note, most of what is here is mostly for dev debugging, the user never directly interacts with the database.

The database is a separate application from the app, the url is specified in the .env file.

The user can log in if their credentials exist within the database. The password is safely stored using a salt hash, the username is a string with a max length of 25. 

Posts are stored on the database with their attributes. Each post has the following attributes, 'user': the person who posted it, 'location': the geographical location specified when the post was created, 'id': the post id, currently just an automatically incrementing integer, 'datapath': where the post is stored, 'posttype': an integer representing the 'type' of post which seperates videos and images.

Likes are stored seperatly from posts so it can track which user liked what post when.

Comments are stored as a string tied to a postId.






 