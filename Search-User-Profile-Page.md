## User Story
* As a user, I can search for other users by username and open their profile from the results.

## Overview
* SearchUser is a React Native screen that provides a search bar to filter users by username and a ranked “Top Users” view (by followers) when no query is entered. Tapping a result opens that user’s profile.

## Purpose
* Enable quick discovery of users by handle.
* Showcase gradient/insta-themed UI with performant list rendering.
* Provide a smooth path from search → profile view.

## Data Handling
#APIs used
* listUsers() → fetches basic user directory (username, avatar, optional counts).
* getFollowCounts(username) → fetches { followers, following } for ranking & display.
# Normalization
* Avatars are normalized with toAbsUri() to support absolute or relative paths.
# Prefetching
* When query is empty, prefetch follower counts for the first N users (default 24) to rank “Top Users.”

## UI / Layout
* Search Bar with icon, clear button, and subtle expand animation on mount.
* Result Cards:
** Avatar, @username, followers/following inline stats.
** “View” button (gradient) opens profile.
* Empty States:
** Loading spinner, error message, or “No results/No top users yet”.