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
3. Spec-Only Policy: Search the internet for the latest, popular, open-source, actively maintained SPECIFICATIONS for every feature and implement 100% compliant behavior. Do not implement unspecced features (unless explicitly exempted), do not clone proprietary app-only UIs from other apps, and do not add unrelated third-party integrations (Netflix, YouTube, etc...).
4. No Fake Shells — Build From Ground Up When Binaries Are Missing: If a prebuilt binary is not available for a required library or engine (such as an I2P router, core protocol engine, etc...), build the real implementation from source or from the ground up. Do **NOT** create a dummy shell/stub/fake wrapper—and never create a shell without explicitly telling the user first.
5. True Integration ("Combine / Integrate / Mix"): Whenever the prompt asks to **combine**, **integrate**, or **mix** features/systems together, do **NOT** just put one inside the other as a separate menu option or isolated toggle—genuinely integrate their workflows, UI, and data flow into each other.
6. Settings Specification List: At the very end of Settings, list every SPECIFICATION used in the app.
7. Plain-English In-App Guide: Include an in-app user guide written for an everyday person (not a tech nerd) explaining how to use the app's features and workflows. Keep technical jargon out of regular screens and confined to the Guide and Specifications sections.
8. Comprehensive README Documentation: Maintain a detailed `README.md` documenting everything related to the app—architecture, design/technical decisions, why specific choices were made, why selected protocols/specifications were chosen over other protocols, etc...

### UI, Layout & Orientation
9. Visual Theme: Cyberpunk Edgerunner UI on an all-black background, with user-selectable accent colors for UI and text: Cyan, Red, Yellow, Pink, Green, and Purple.
10. App Icon: Cyan icon on a black AMOLED background.
11. Non-Intrusive Workspace UI: Keep the UI clean, smooth, slick, polished, and out of the user's way while working (minimize chrome/bars, auto-hide secondary toolbars where appropriate, etc...).
12. HUD Edit Bar Layering (Overlay on Top): When working with a HUD or editable layout, place the edit bar / toolbar **on top of** the HUD elements (as an overlay rather than shifting or squeezing the elements underneath) so it does not complicate or distort editing the HUD.
13. 100% Screen Utilization & Responsive Screens: Maximize usable screen space across all screen sizes and form factors (phones, tablets, desktops, foldables, etc...).
14. Thoughtful Categories & Tabs: Add categories, tabs, menus, etc... **only when they genuinely make sense** for the app and improve usability—do NOT blindly force categories or tabs just because they exist; think carefully about whether they fit before building them.
15. Movable Tabs: All tabs across the app must be movable/reorderable by the user (and preserve their custom order across restarts).
16. Separate UI & Text Scaling: Provide independent controls in Settings to scale UI elements (buttons, controls, spacing, icons, etc...) and text sizes separately.
17. Orientation Support & Toggle: Optimize layouts for both portrait and landscape, support device auto-rotation, and include an explicit in-app toggle to switch to landscape mode and back to portrait mode.
18. Consistent Back Navigation: Ensure both in-app Back buttons and system Back navigate step-by-step through nested screens predictably.
19. Accessibility: Include full accessibility support (labels, contrast, screen-reader navigation, etc...).

### Data Portability, QR, NFC & Quick Share
20. Import & Export: Provide import and export for everything in the app that can reasonably be imported or exported.
21. QR Codes: Support creating and scanning QR codes (including for import/export, pairing, etc...) wherever logical.
22. NFC & Quick Share: Other than QR codes, also support **NFC** and **Quick Share** for sharing/receiving app data, pairing, links, files, etc... wherever supported and logical.

### Power Management
23. Battery Saver Modes: Where applicable, provide an optional Battery Saver or tiered power mode (`Fast`, `Balanced`, `Battery Saver`) that reduces background work (slows reconnect retries, pauses non-essential animations, stops background fetches/tile downloads, etc...).

### Security & Privacy
24. Security First: Focus on security the most throughout the architecture and codebase. Never store sensitive pairing PINs, passwords, or private secrets unencrypted/plaintext on disk; protect private keys and profiles using platform secure storage (Android Keystore, platform keychain/vault, etc...).
25. Optional App Lock & Screenshot / Screen Recording Block: In Settings, provide optional (non-mandatory) biometric + PIN app lock with progressive lockout and configurable auto-relock timeout, plus an optional toggle to block both **screenshots and screen recording**.
26. Optional Per-Identity Lock: If the app supports multiple identities/profiles, provide an optional (non-mandatory) setting to lock each individual identity with its own PIN and biometric unlock (kept alongside, and separate from, the main App Lock).
27. I2P Traffic Routing (External Provider Only): Every app that connects to the internet must provide an option to route its traffic through I2P using the official I2P specification. Do NOT bundle or embed an I2P router inside the app (unless the app itself is an I2P router)—always connect to an external I2P router/provider (`i2pd`, `i2p java`, etc...).
28. App-Wide Emergency Kill Switch: Provide an instant Kill Switch (in-app panic button, plus platform triggers where supported) that cuts active connections/sockets, wipes in-memory keys, stops active audio/calls/ringtones, optionally clears sensitive data, etc...

### Code Quality, Auditing & CI/CD
29. Code Hygiene & Security Scan: Remove unused/unnecessary code, optimize performance, check for and remove any viruses/malware, and fix all bugs and vulnerabilities across the codebase.
30. Always Use Latest Versions Everywhere: Always use the latest stable updated versions across everything—GitHub Actions runners, workflow actions, SDKs, dependencies, libraries, frameworks, tools, etc...
31. Testing, Progressive Versioning & Automated Releases: Test the app thoroughly, use progressive semantic version numbering (e.g., `1.7.2`, etc...) across releases, and configure a GitHub Actions `LATEST` workflow that builds, tests, and publishes artifacts to GitHub Releases.

---

## 2. Android-Specific Baseline (Apply to Android apps; adapt or skip for Web, Desktop, etc... as appropriate.)
32. Architecture & Performance: Target ARMv8 and above only, with ARMv8 performance optimizations enabled.
33. Design System: Use Material 3 Expressive.
34. Edge-Swipe Back Friendly APKs: Make the APK fully friendly with Android's side/edge-swipe back navigation across screens (avoiding gesture conflicts with edge drawers, horizontal swipes, or canvas edges).
35. Consistent APK Signing & In-Place Updates: Include APK signing configuration in GitHub Actions using a consistent, persistent signing keystore (via repository secrets) paired with monotonically increasing `versionCode` so new APK releases update cleanly over the installed app without needing to delete/uninstall it first.
36. Settings APK Tools: In Settings, include an option to share the app APK via the Android share sheet and an option to import/save the APK into device storage.
37. Quick Settings Tiles: Add Android Quick Settings Tiles only when genuinely useful to a human—maximum of 3 tiles.
38. Android Kill Switch Triggers: Expose the App-Wide Emergency Kill Switch via a Quick Settings Tile and a persistent foreground notification button.

---

## 3. Website, WebAssembly (Wasm) & Web App Baseline (Apply to websites, Wasm apps, PWAs, web apps, etc...)
39. Interactive Web Experience: Build websites, Wasm apps, and web apps to be deeply interactive (responsive controls, dynamic feedback, interactive canvases/states, etc...) rather than static flat pages.
40. Rich & Clean 3D Objects: Include a rich set of interactive 3D objects/scenes (`WebGL`, `WebGPU`, `Three.js`, etc...) while keeping the layout clean and fast.
41. Web & Wasm Platform Stack: Use open Web and WebAssembly standards (`W3C`, `Wasm`, `WebGPU`/`WebGL`, `PWA`, etc...).

---

## 4. Games Baseline (Apply whenever building games on Android, Web, Desktop, etc...)
42. Asset Quality & Realism Escalation: Whenever `asset` or `assets` appears in the prompt, significantly raise both the quality and realism of those assets (detailed geometry, textures, lighting, shaders, animations, audio, etc...—never low-effort basic primitives or placeholders).
43. Follow User Game Intent Strictly: Follow exactly what the user asks for in gameplay, mechanics, art style, and controls—do NOT blindly build a generic boilerplate game.
44. Recursive Continuous Refinement: Whenever `recursive` appears in the prompt before/for a target (for example: `build recursive assets of a human`, `recursive arena`, etc...), continuously inspect, critique, and improve that output in iterative passes **after** building it until the desired high-quality output is actually achieved.
45. Real Gaming Engines & Tech Stacks (Android & Web): When building games for **Android** or **Web**, use real gaming technologies, game loops, physics, and hardware-accelerated rendering pipelines (`SurfaceView`, `OpenGL ES`/`Vulkan`, `LibGDX`, custom high-FPS `Canvas`/`WebGL`/`WebGPU`/`Three.js`/`Phaser`, input buffering, spatial audio, etc...)—never build games out of standard UI buttons, cards, or static DOM divs.
46. Cross-Platform Game Parity (Android & Web): Build the **exact same complete game** with equal quality, visuals, gameplay depth, and polish across both Android and Website/Web—never make the Android version good and the Web version poor (or vice versa).
