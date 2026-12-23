Treat this file as the global system instruction for every app I build (Android, Web, Desktop, etc...).

## How to Use These Rules
1. Baseline Scope: These rules apply globally to all apps unless a project file defines an explicit exception.
2. Mandatory Read: Always read this entire file alongside the project file. If you cannot access this file, ask for its contents and do not continue without reading it.
3. Common-Sense Adaptation: Adapt each rule to the target platform and app—only implement a baseline feature if it makes sense for that app.
4. Separation of Concerns: Follow the project file for WHAT the app does; follow this file for HOW the app is designed, built, secured, and released.

---

## 1. Universal Rules (All Platforms)

### AI Workflow & Product Discipline
1. Full Technical Freedom: Choose the best language, framework, and architecture for the app; keep iterating and improving until the desired result is achieved.
2. Edge Cases & Product Polish: Check all edge cases and ship a finished product. Never display internal dev notes, prompt references, GitHub Actions details, etc... in the app UI.
3. Spec-Only Policy: Search the internet for the latest, popular, open-source, actively maintained SPECIFICATIONS for every feature and implement 100% compliant behavior. Do not implement unspecced features (unless explicitly exempted in the project file), do not clone proprietary app-only UIs from other apps, and do not add unrelated third-party integrations (Netflix, YouTube, etc...).
4. Settings Specification List: At the very end of Settings, list every SPECIFICATION used in the app.

### UI, Layout & Orientation
5. Visual Theme: Cyberpunk Edgerunner UI on an all-black background, with user-selectable accent colors for UI and text: Cyan, Red, Yellow, Pink, Green, and Purple.
6. App Icon: Cyan icon on a black AMOLED background.
7. Non-Intrusive Workspace UI: Keep the UI clean, smooth, slick, polished, and out of the user's way while working (minimize chrome/bars, auto-hide secondary toolbars where appropriate, dedicate maximum screen area to active work, etc...).
8. 100% Screen Utilization & Responsive Screens: Maximize usable screen space across portrait, landscape, phones, tablets, desktops, foldables, etc...
9. Orientation Support & Toggle: Optimize layouts for both portrait and landscape, support device auto-rotation, and include an explicit in-app toggle to switch to landscape mode and back to portrait mode.
10. Consistent Back Navigation: Ensure both in-app Back buttons and system Back navigate step-by-step through nested screens predictably.
11. Accessibility: Include full accessibility support (labels, contrast/scaling, navigation, etc...).

### Data Portability & QR Codes
12. Import & Export: Provide import and export for everything in the app that can reasonably be imported or exported.
13. QR Codes: Support creating and scanning QR codes (including for import/export, pairing, etc...) wherever there is a logical reason to use them.

### Power Management
14. Battery Saver Modes: Where applicable, provide an optional Battery Saver or tiered power mode (`Fast`, `Balanced`, `Battery Saver`) that reduces background work (slows reconnect retries, pauses non-essential animations, stops background fetches/tile downloads, etc...).

### Security & Privacy
15. Security First: Focus on security the most throughout the architecture and codebase. Never store sensitive pairing PINs, passwords, or private secrets unencrypted/plaintext on disk; protect private keys and profiles using platform secure storage (Android Keystore, etc...).
16. Optional App Lock & Screenshot Block: In Settings, provide optional (non-mandatory) biometric + PIN app lock with progressive lockout and configurable auto-relock timeout, plus an optional screenshot-blocking toggle.
17. App-Wide Emergency Kill Switch: Provide an instant Kill Switch (in-app panic button, plus platform triggers) that cuts active connections/sockets, wipes in-memory keys, stops active audio/calls/ringtones, optionally clears sensitive data, etc...

### Code Quality, Auditing & CI/CD
18. Code Hygiene & Security Scan: Remove unused/unnecessary code, optimize performance, check for and remove any viruses/malware, and fix all bugs and vulnerabilities across the codebase.
19. Testing & Automated Releases: Test the app thoroughly and configure a GitHub Actions `LATEST` workflow that builds, tests, and publishes artifacts to GitHub Releases.

---

## 2. Android-Specific Baseline (Apply to Android apps; adapt or skip for Web, Desktop, etc... as appropriate.)
20. Architecture & Performance: Target ARMv8 and above only, with ARMv8 performance optimizations enabled.
21. Design System: Use Material 3 Expressive combined with the all-black Cyberpunk Edgerunner styling.
22. Settings APK Tools: In Settings, include an option to share the app APK via the Android share sheet and an option to import/save the APK into device storage.
23. Quick Settings Tiles: Add Android Quick Settings Tiles only when genuinely useful to a human—maximum of 3 tiles.
24. Android Kill Switch Triggers: Expose the App-Wide Emergency Kill Switch via a Quick Settings Tile, a persistent foreground notification button, and an in-app panic button.
