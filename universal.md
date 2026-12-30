# Universal Rules

## Workflow & Docs
1. Full technical freedom (language, framework, architecture); iterate until desired result.
2. Check all edge cases; ship product-ready UI (no dev notes, prompt refs, or GitHub Actions chatter in UI).
3. Specs-only: search internet for latest, popular, open-source, actively maintained SPECIFICATIONS; 100% compliance; no unspecced features (unless exempted), no cloning proprietary app-only UIs, no unrelated 3rd-party integrations (Netflix, YouTube, etc...).
4. Missing binary = build real implementation from source/ground up (e.g., I2P router, core engines). Never create dummy shells/stubs without informing the user first.
5. True integration ("combine/integrate/mix"): fuse workflows, UI, and data flow into each other—never tuck one inside the other as a separate menu option.
6. End of Settings: list every SPECIFICATION used.
7. Plain-English In-App Guide for everyday users (keep tech jargon confined to Guide and Specs).
8. Detailed `README.md`: document architecture, technical decisions, why options/protocols/specs were chosen over alternatives, etc...

## UI, Layout & Orientation
9. Theme: Cyberpunk Edgerunner UI, all-black background, selectable accent/text colors: `Cyan, Red, Yellow, Pink, Green, Purple`.
10. App icon: cyan on black AMOLED background.
11. Non-intrusive, clean, smooth, slick workspace UI that stays out of the user's way while working (minimal chrome, auto-hide secondary toolbars, etc...).
12. HUD / layout editors: overlay edit bar **on top of** HUD elements (never shift/squeeze elements underneath).
13. 100% screen space utilization across all devices (phones, tablets, desktops, foldables, etc...).
14. Add categories, tabs, menus, etc... only when genuinely useful—never force blindly.
15. All tabs must be movable/reorderable with persisted order.
16. Separate UI scaling and text scaling controls in Settings.
17. Optimize portrait + landscape; auto-rotate + explicit in-app landscape/portrait toggle.
18. Predictable step-by-step Back navigation (in-app Back + system Back).
19. Full accessibility support (labels, contrast, screen-reader navigation, etc...).

## Portability & Power
20. Import & export for everything reasonably importable/exportable.
21. QR code scan & create (for import/export, pairing, etc...) wherever logical.
22. Support **NFC** and **Quick Share** alongside QR where supported and logical.
23. Battery Saver / tiered power modes (`Fast`, `Balanced`, `Battery Saver`) where applicable (slower retries, pause animations, stop background fetches/downloads, etc...).

## Security & Privacy
24. Security first: never store plaintext pairing PINs, passwords, or secrets on disk; protect keys/profiles in secure storage (Android Keystore, platform keychain/vault, etc...).
25. Optional Settings toggles: biometric + PIN app lock (progressive lockout, auto-relock timer) and block **screenshots + screen recording**.
26. Optional per-identity PIN + biometric lock if multi-identity exists (separate from App Lock).
27. Internet apps: option to route traffic through I2P via external router (`i2pd`, `i2p java`, etc...)—never bundle an I2P router unless the app itself is an I2P router.
28. App-wide Emergency Kill Switch (in-app panic button + platform triggers): cut active sockets, wipe in-memory keys, stop audio/calls/ringtones, optional sensitive data clear, etc...

## Quality & CI/CD
29. Clean unused code, optimize performance, remove viruses/malware, fix all bugs/vulnerabilities.
30. Always use latest stable updated versions everywhere (GitHub runners, actions, SDKs, deps, libs, tools, etc...).
31. Test thoroughly; progressive semantic versioning (`1.7.2`, etc...); GitHub Actions `LATEST` workflow publishing to GitHub Releases.
