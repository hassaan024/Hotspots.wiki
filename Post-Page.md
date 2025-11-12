## User Story: As a user, I have a posts page where I can view photos/videos shared by others in a feed layout

## Overview: 
The PostsPage is a React Native screen that shows posts pulled from the backend. Each post includes the username, profile picture, media (photo or video), and basic interactions like like, comment, and share. The page also supports pull-to-refresh, so users can easily reload the latest posts.

## Purpose: 
* Create a main feed where users can view shared content.
* Practice rendering lists, handling media, and using gestures in React Native.
* Work with async API calls for loading, refreshing, and handling errors.
* Add real-world interactions like liking, commenting, and following.

## Data Handling:
* Posts are fetched from the backend using the listPosts() function.
* Each post includes:
  * Username
  * Profile picture
  * Caption or title
  * Media file (image or video)
  * Likes count and comments
* When the user opens the comment section, we call getPostWithComments() to show all comments for that post.

## User Interface:
* Posts show up in a vertical list using FlatList.
* Each post includes:
  * Profile info (username + icon)
  * Media (photo or video)
  * Caption (if available)
  * Buttons for Like, Comment, and Share
  * 1–2 comments visible under the post (preview)
* Clicking the comment button opens a modal with all comments and a text box to add a new one.
* The layout adjusts to fit different screen sizes.

## Interaction:
* Scroll up and down to browse the feed.
* Pull down to refresh and load new posts.
* Tap buttons to like, comment, or share.
* You can also follow/unfollow users directly from their post header.

## Features Summary:
* Media Feed - Shows posts (photos/videos) from all users
* Pull to Refresh - Reloads the latest posts
* Like Button - Lets users like/unlike posts
* Comment Preview - Shows the first 1–2 comments under each post
* Comment Modal - Clicking “Comment” shows all comments
* Follow/Unfollow - Follow or unfollow post authors
* Share Option - Share post externally
* Edit Option - (in profile page) edit caption if needed









