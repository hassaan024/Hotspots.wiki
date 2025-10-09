## About the App
- Hotspots is a mobile application that allows users to capture and view photos tied to specific locations on a shared map.  
- The concept is inspired by location-based social platforms like Snap Map, but designed for a localized environment — for example, a university campus. 
- The goal is to provide a simple, interactive way for users to:
- See where activity is happening through a live heatmap.
- Tap on areas to view pictures shared by other users.
- Post their own images to contribute to the community map.
- The app is built using React Native (Expo) and currently targets Android devices through the Android Studio Emulator.

---

## Core Features (Planned)

Interactive Campus Map
- Displays hotspots of user activity using a heatmap overlay.
- Tap on a location to view recent posts.

Post Content
- Users can post photos with a caption.
- Posts are tied to the user’s geolocation.

Bottom Navigation Bar
- Quickly navigate between Map and Posts pages.
- Persistent across the app.

Offline Clickable Build
- The app can be installed as a release APK, allowing users to tap and open the app without running a terminal or Metro server.

### Technology Stack
- Frontend: React Native (Expo)
- Platform: Android (via Emulator)
- Backend (planned): SQL-based API for storing and retrieving posts
- Build System: Gradle + Expo Prebuild
- Dev Tools: Android Studio Emulator, Node.js

### Project Goals
- Build a fully functional mobile app that runs locally without external hosting.
- Demonstrate core navigation, posting, and map features in a stable release APK.
- Document the development process clearly with one wiki page per user story.
- Showcase teamwork through modular frontend/backend structure.