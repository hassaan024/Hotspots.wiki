# User Story: Viewing Posts on a Map
>## # #  Story: As a user, I can see a map of posts.

---

### Goals & Scope
* Display an interactive map that visually represents all posts based on their geolocation.
* Integrate Google Maps API into the project for real-time rendering.
* Fetch and display post coordinates from the backend.
* use marker clusters to create a heatmap when multiple posts exist in close proximity.

---

### Why These Choices
* Google Maps API: Industry-standard with robust mobile support and precise geolocation rendering.
* Marker Clustering: Prevents visual clutter by grouping nearby markers, improving user experience at multiple zoom levels.
* React Hooks: Using useEffect and useRef simplifies map initialization and ensures cleanup when unmounted.
* Environmental Variables: Keeps API keys and URLs secure, allowing easy migration from dev to production.

---

Design Decisions
* MapPage.web.js handles both the map rendering and data fetching logic in one modular component.
* Added location clustering via @googlemaps/markerclusterer for cleaner UI and performance optimization.
* Used helper functions to load the Google Maps SDK only once to avoid reload issues.
* User geolocation is integrated to center the map on the current user.
* Created a clear fallback behavior:
     * If location fetch fails -> default to Uluru as a placeholder.
     * If posts fail to load -> display the map with no markers

