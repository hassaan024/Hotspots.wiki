# User Story: App Opens to a Landing Page

**Story:**  
> As a user, I can open the app and see a basic landing page.

***


## Goals & Scope
- Create a React Native (Expo) project.
- Implement a minimal landing page with a dummy welcome message.
- Run on the **Android emulator** in Android Studio.
- Package as a **clickable APK** so it works without the terminal.
- Document the build/run steps for teammates.

Out of scope: backend integration, map, posts, navigation beyond a simple shared navbar.

***

## Design Decisions

### React Native + Expo
- **Fast iteration** (hot reload).
- Cross-platform approach, but we’ll start with Android to reduce risk.
- Expo tools simplify native config and bundling.

### Android (vs iOS)
- macOS can build & run Android emulators easily.
- iOS requires Xcode/device provisioning and has extra gatekeeping—higher setup time.
- Our class constraints prioritize **local + simple**.

### Emulator-first workflow
- Everyone on the team can reproduce the same environment.
- No dependency on real devices or networks.

### “Clickable” build
- Professors/judges can **tap an icon** and run the demo with the terminal closed.
- We produce a **Release APK** that bundles JS (no Metro server).

### Two Android builds** for different needs:
- Dev build (with Metro) for hot reload.
- Release APK (bundled JS) for a no-terminal, tappable demo.


