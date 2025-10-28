## User Story: As a user, I can view my profile page to see my avatar, follower/following counts, and a grid of my own posts (images/videos) in a 3-column layout.

## Overview: 
ProfilePage is a React Native (Expo) screen that renders a profile header (avatar, stats, and username) and a grid of the user’s uploaded posts.
It supports pull-to-refresh, lazy loading, and a blurred modal viewer when tapping on a post.

## Purpose: 
* Provide a personal hub where users can view their uploaded content.
* Demonstrate React Native concepts like grid rendering, modal overlays, and data fetching.
* Serve as a base for future profile features such as editing bio or managing media.

## Data Handling:
* Posts are fetched from a backend API with the help of the listPosts function.
* Each post includes: username, the type of post, and the path to the image 

## User Interface:
* Posts are fetched using listUserPosts(username) from the backend API.
* Each post contains: 
** postid: Unique identifier
** posttype: 0 (image) or 1 (video)
** datapath: Filename for image/video
** thumbpath: Thumbnail for video (optional)
** Follower and following counts are fetched using getFollowCounts(username).
** Media URLs are constructed using:

## Gesture and Interaction:
* Header Section
** Avatar (circular image)
** Stats: Posts, Followers, Following
** Username with Logout button

* Posts Grid
** 3-column layout using FlatList
** Each tile displays an image or thumbnail
** Tap to open a fullscreen modal viewer

* Fullscreen Viewer
** Displays selected media
** Includes blurred background and placeholders for future like/comment/share buttons