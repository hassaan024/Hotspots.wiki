## Dev story: My features are fully integrated within the application.

### Note, most of what is here is mostly for dev debugging, the user never directly interacts with the database.

The database is a separate application from the app, the url is specified in the .env file, make sure you are logged into the hamachi network.

The user can log in if their credentials exist within the database. The password is safely stored using a salt hash, the username is a string with a max length of 25. 

Posts are stored on the database with their attributes. Each post has the following attributes, 'user': the person who posted it, 'location': the geographical location specified when the post was created, 'id': the post id, currently just an automatically incrementing integer, 'datapath': where the post is stored, 'posttype': an integer representing the 'type' of post which seperates videos and images.

Posts are loaded in a most-recent first order.

Posts are almost always referenced using the postId, it is unique and auto-incrementing.

Likes are stored seperatly from posts so it can track which user liked what post when, look at api.js for reference.

Comments are stored as a string tied to a postId.







 