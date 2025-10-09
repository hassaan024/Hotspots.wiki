# 🧭 User Story: Navigating the App

> **Story:** As a user, I can navigate the app using a bottom navigation bar.

---

### Goals & Scope
- Create a **reusable navbar component** at the bottom of the app.  
- Add the project name **“Hotspots”** to the left side of the navbar.  
- Add **“Map”** and **“Posts”** buttons on the right side of the navbar.  
- Implement **page routing** so that navigation is functional between pages.  
- Ensure the navigation bar remains consistent across all screens.

---

### Why These Choices
- **Bottom Navbar**: Standard mobile UX pattern—easy thumb reach and visually clean.  
- **Shared Component**: Creating a single `Navbar.js` file avoids repeating UI on each page.  
- **React Native state management** (basic `useState`) was sufficient for toggling between pages for this sprint.  
- **React Native Navigation libraries** were not required since there are only two pages.

---

### Design Decisions
- **Dark Theme** applied globally using a `styles.js` file, ensuring consistency.  
- **Hotspots logo text** placed left-aligned to anchor the navbar visually.  
- **Buttons for “Map” and “Posts”** placed on the right, styled as touchable text for now.  
- Navigation is handled **inside `App.js`** using a `page` state to toggle between `MapPage` and `PostsPage`.  
- Navbar is imported **once** in `App.js`, making it globally persistent.

**File structure (relevant parts):**
mobile_app/
├── App.js
├── components/
│   └── Navbar.js
├── pages/
│   ├── MapPage.js
│   └── PostsPage.js
└── styles.js
