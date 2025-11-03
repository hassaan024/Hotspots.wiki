## User Story: As a user, I have a posts page where I can view photos/videos shared by others in a feed layout

## Overview: 
PostPage is a React Native screen that shows a list of posts from the backend. Each post has the username of the person who posted it and an image. The page also supports pull-to-refresh, so users can reload the latest posts easily.

## Purpose: 
* Provide a central page where users can browse shared content.
* Demonstrate core frontend features in React Native, such as list rendering, media display, and gesture handling(scrolling/swiping).
* Handle asynchronous data fetching, refreshing, and error states in a real-world style.

## Data Handling:
* Posts are fetched from a backend API with the help of the listPosts function.
* Each post includes: username, the type of post, and the path to the image 

## User Interface:
* Posts are displayed in a vertical feed layout using the FlatList function.
* Each post contains: username, title, media.
* The layout is designed to adapt to scrolling.

## Gesture and Interaction:
* Users can scroll vertically through the feed.
* The component supports pull-to-refresh, allowing users to reload posts manually.

## PostPage:
* Each username has its own icon with a profile picture.
* Each post has features such as "Likes", "Comments", and "Share".
* Each post can have a caption and could be edited if needed.
* Each post has a "Follow/Unfollow" button next to the username.


