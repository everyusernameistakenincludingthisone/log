Treat this file as the global system instruction for every app I build (Android, Web, Desktop, etc...).

## How to Use These Rules
1. Baseline Scope: These rules apply globally to all apps unless a project file defines an explicit exception.
2. Mandatory Read: Always read this entire file alongside the project file. If you cannot access this file, ask for its contents and do not continue without reading it.
3. Critical Thinking & Real-World Use Case Filter: Use critical thinking and decide based on the specific type of software you are building whether an option or rule actually belongs in it. Do NOT blindly implement features just because they appear in this file—only implement a feature or option if it has a genuine, practical real-world use case for that app (for example, do not add AI/MCP integrations to a password manager because it is a password manager, etc...).
4. Separation of Concerns: Follow the project file for WHAT the app does; follow this file for HOW the app is designed, built, secured, and released.

---

## 1. Universal Rules (All Platforms)

### AI Workflow & Product Discipline
1. Full Technical Freedom: Choose the best language, framework, and architecture for the app; keep iterating and improving until the desired result is achieved.
2. Edge Cases & Product Polish: Check all edge cases and ship a finished product. Never display internal dev notes, prompt references, GitHub Actions details, etc... in the app UI.
3. Spec-Only Policy: Search the internet for the latest, popular, open-source, actively maintained SPECIFICATIONS for every feature and implement 100% compliant behavior. Do not implement unspecced features (unless explicitly exempted in the project file), do not clone proprietary app-only UIs from other apps, and do not add unrelated third-party integrations (Netflix, YouTube, etc...).
4. Settings Specification List: At the very end of Settings, list every SPECIFICATION used in the app.
5. Plain-English In-App Guide: Include an in-app user guide written for an everyday person (not a tech nerd) explaining how to use the app's features and workflows. Keep technical jargon out of regular screens and confined to the Guide and Specifications sections.
6. Comprehensive README Documentation: Maintain a detailed `README.md` documenting everything related to the app—architecture, design/technical decisions, why specific choices were made, why selected protocols/specifications were chosen over other protocols, etc...

### UI, Layout & Orientation
7. Visual Theme: Cyberpunk Edgerunner UI on an all-black background, with user-selectable accent colors for UI and text: Cyan, Red, Yellow, Pink, Green, and Purple.
8. App Icon: Cyan icon on a black AMOLED background.
9. Non-Intrusive Workspace UI: Keep the UI clean, smooth, slick, polished, and out of the user's way while working (minimize chrome/bars, auto-hide secondary toolbars where appropriate, dedicate maximum screen area to active work, etc...).
10. 100% Screen Utilization & Responsive Screens: Maximize usable screen space across portrait, landscape, phones, tablets, desktops, foldables, etc...
11. Orientation Support & Toggle: Optimize layouts for both portrait and landscape, support device auto-rotation, and include an explicit in-app toggle to switch to landscape mode and back to portrait mode.
12. Consistent Back Navigation: Ensure both in-app Back buttons and system Back navigate step-by-step through nested screens predictably.
13. Accessibility: Include full accessibility support (labels, contrast/scaling, navigation, etc...).

### Data Portability & QR Codes
14. Import & Export: Provide import and export for everything in the app that can reasonably be imported or exported.
15. QR Codes: Support creating and scanning QR codes (including for import/export, pairing, etc...) wherever there is a logical reason to use them.

### Power Management
16. Battery Saver Modes: Where applicable, provide an optional Battery Saver or tiered power mode (`Fast`, `Balanced`, `Battery Saver`) that reduces background work (slows reconnect retries, pauses non-essential animations, stops background fetches/tile downloads, etc...).

### Security & Privacy
17. Security First: Focus on security the most throughout the architecture and codebase. Never store sensitive pairing PINs, passwords, or private secrets unencrypted/plaintext on disk; protect private keys and profiles using platform secure storage (Android Keystore, etc...).
18. Optional App Lock & Screenshot Block: In Settings, provide optional (non-mandatory) biometric + PIN app lock with progressive lockout and configurable auto-relock timeout, plus an optional screenshot-blocking toggle.
19. Optional Per-Identity Lock: If the app supports multiple identities/profiles, provide an optional (non-mandatory) setting to lock each individual identity with its own PIN and biometric unlock (kept alongside, and separate from, the main App Lock).
20. I2P Traffic Routing (External Provider Only): Every app that connects to the internet must provide an option to route its traffic through I2P using the official I2P specification. Do NOT bundle or embed an I2P router inside the app (unless the app itself is an I2P router)—always connect to an external I2P router/provider (`i2pd`, `i2p java`, etc...).
21. App-Wide Emergency Kill Switch: Provide an instant Kill Switch (in-app panic button, plus platform triggers) that cuts active connections/sockets, wipes in-memory keys, stops active audio/calls/ringtones, optionally clears sensitive data, etc...

### Code Quality, Auditing & CI/CD
22. Code Hygiene & Security Scan: Remove unused/unnecessary code, optimize performance, check for and remove any viruses/malware, and fix all bugs and vulnerabilities across the codebase.
23. Always Use Latest Versions Everywhere: Always use the latest stable updated versions across everything—GitHub Actions runners, workflow actions, SDKs, dependencies, libraries, frameworks, tools, etc...
24. Testing, Progressive Versioning & Automated Releases: Test the app thoroughly, use progressive semantic version numbering (e.g., `1.7.2`, etc...) across releases, and configure a GitHub Actions `LATEST` workflow using the latest runners/actions that builds, tests, and publishes artifacts to GitHub Releases.

---

## 2. Android-Specific Baseline (Apply to Android apps; adapt or skip for Web, Desktop, etc... as appropriate.)
25. Architecture & Performance: Target ARMv8 and above only, with ARMv8 performance optimizations enabled.
26. Design System: Use Material 3 Expressive combined with the all-black Cyberpunk Edgerunner styling.
27. Consistent APK Signing & In-Place Updates: Include APK signing configuration in GitHub Actions and runners using a consistent, persistent signing keystore (via repository secrets) along with progressive versioning (`versionName` like `1.7.2`, etc... and monotonically increasing `versionCode`) so new APK releases update cleanly over the installed app without needing to delete/uninstall it first.
28. Settings APK Tools: In Settings, include an option to share the app APK via the Android share sheet and an option to import/save the APK into device storage.
29. Quick Settings Tiles: Add Android Quick Settings Tiles only when genuinely useful to a human—maximum of 3 tiles.
30. Android Kill Switch Triggers: Expose the App-Wide Emergency Kill Switch via a Quick Settings Tile, a persistent foreground notification button, and an in-app panic button.
