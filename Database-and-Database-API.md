## Dev story: My features are fully integrated within the application.

### Note, most of what is here is mostly for dev debugging, the user never directly interacts with the database.

The database is a separate application from the app, the url is specified in the .env file, make sure you are logged into the hamachi network.

The user can log in if their credentials exist within the database. The password is safely stored using a salt hash, the username is a string with a max length of 25. 

Posts are stored on the database with their attributes. Each post has the following attributes, 'user': the person who posted it, 'location': the geographical location specified when the post was created, 'id': the post id, currently just an automatically incrementing integer, 'datapath': where the post is stored, 'posttype': an integer representing the 'type' of post which seperates videos and images.

Posts are loaded in a most-recent first order.

Posts are almost always referenced using the postId, it is unique and auto-incrementing.

Likes are stored seperatly from posts so it can track which user liked what post when, look at api.js for reference.

Comments are stored as a string tied to a postId.

Schema are provided for reference:
posts:
<img width="2521" height="129" alt="image" src="https://github.com/user-attachments/assets/af2162e1-4b19-433a-9541-46bd10144973" />
users:
<img width="1230" height="70" alt="image" src="https://github.com/user-attachments/assets/cb7856af-e1de-41bb-afa4-c3d879065075" />
followers:
<img width="797" height="84" alt="image" src="https://github.com/user-attachments/assets/63a78ba0-3cdc-4f87-bfa9-66cc0d6a679e" />
comments:
<img width="1971" height="133" alt="image" src="https://github.com/user-attachments/assets/6938eadc-eae0-47c7-af03-6e3bd6d37206" />
postlikes:
<img width="895" height="163" alt="image" src="https://github.com/user-attachments/assets/b3ef7964-5dfb-4523-803e-9533cea59cdc" />






 