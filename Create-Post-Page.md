## User Story: As a user, I can upload an image (or video) and share it as a new post, complete with a caption and automatically detected location.

## Overview: 
* CreatePostPage is a React Native (Expo) screen that allows users to select media, add captions, and post content to the backend.
* It integrates device features like the image picker and geolocation, ensuring each post includes media and location metadata before submission.

## Purpose: 
* Provide an intuitive interface for users to create posts directly from their device.
* Demonstrate integration with device APIs such as camera roll and GPS.
* Serve as a foundation for future features like tagging, filters, or post scheduling.

## Data Handling:
* Media Upload:
> Uses expo-image-picker to select images or videos.
> The selected file is uploaded using the uploadImage API helper.

*Post Creation:
> A new post object is sent to the backend using the createPost function.
> Each post includes:
> > postedby: Current logged-in user (from AuthContext)
> > posttype: 0 for image, 1 for video
> > datapath: Uploaded file path on the server
> > thumbpath: Thumbnail for videos
> > location: Automatically detected or manually entered location
> > caption: User-provided text description

* Location Detection:
> Uses Expo Location API (native) or browser navigator.geolocation (web).
> Reverse geocoding converts coordinates into readable labels (city, region, country).

## User Interface:
* Title Row:
> “Create Post” displayed with an Instagram-style gradient border.

* Image Preview:
> Displays the selected media; fallback placeholder if none selected.

* Action Buttons:
> Choose Image → Opens file picker.
> Clear → Resets all fields.

* Caption Box:
> Text input for user to add captions (up to 2200 characters).
> Character counter below input.

* Location Box:
> Automatically filled after selecting image.
> Can be edited manually if needed.

* Post Button:
> Disabled until an image is selected and location is confirmed.
> Shows confirmation banner after successful upload.

## Gesture and Interaction:
* Tap “Choose Image” → Opens media picker.
* Tap “Post” → Uploads file, detects location, and sends post data to backend.
* Tap “Clear” → Removes selected image and caption.
* Automatic Location Fetch: Runs when user selects an image.

## Navigation
> Accessible via Create Post Icon in the bottom navbar.
> Navigation key: "createPost" in App.js.
> File path: /pages/CreatePostPage.js.