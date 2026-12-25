# App Name
Freesurf

# System Baseline
Follow all rules in `system-instruction.md` (`https://github.com/everyusernameistakenincludingthisone/log/blob/main/system-instruction.md`). Ask for its contents if inaccessible and do not continue without reading it.

# Purpose
A hardened, everyday consumer Android Freenet browser with a **bundled Freenet node backend** (`https://freenet.org/build/manual/`), delivering full modern Chrome/Firefox browsing for Freenet sites and decentralized apps.

# Core Architecture & Backend
- **Bundled Modern Freenet Backend (`freenet/freenet-core`, NOT Legacy Hyphanet/Java):** Bundle the real Rust **`freenet/freenet-core`** node inside the app (NOT the legacy Java Hyphanet/`fred` network). Follow the proven community Android node approach (`freenet-android-node` / `aarch64-linux-android` native JNI build of upstream `freenet-core` with `redb`, `wasmtime-backend`, `websocket`, `trace`, etc...) running cleanly in an Android foreground service with simple Start/Pause/Stop and power/Wi-Fi controls.
- **Freenet-First Browsing (Internet Permitted):** Focus Freesurf on surfing **Freenet static websites, decentralized apps (contracts/delegates/web UIs), local node gateway URLs, and `freenet.org/open` links**. Normal internet connectivity required for Freenet peer-to-peer networking or gateway/HTTPS links is permitted and does not need to be blocked.
- **Everyday Browser UX (Not a Tech-Nerd Tool):** Keep the main browsing interface as clean, fast, and intuitive as Chrome or Firefox—tuck node stats/controls cleanly into the drawer/Settings so regular users can surf Freenet without facing developer clutter.

# Complete Modern Browser Parity (Chrome & Firefox)
- **Implement Everything a Modern Browser Has:** Build **all** modern features expected in mainstream browsers like **Chrome, Firefox, etc...** plus full support for Freenet sites/apps—do **not** limit yourself to just a few basic controls.
- **Examples (Not a Limit):** Smart address/search bar (Freenet keys/links, `freenet.org/open` handling, node dashboard quick-access), tabs, private tabs, tab groups, pinned/reopened tabs, bookmarks, folders, reading list, offline saved pages, history, full download manager, in-app media/PDF/image viewing, reader mode, force-dark/page zoom, find in page, desktop-site toggle, per-site permissions, ad/tracker/script blocking, custom start page (with Freenet app directory/bookmarks), QR link sharing/scanning, etc... **Treat these strictly as examples—implement every modern browser feature that makes sense for Freesurf.**

# Top-Priority Security & Sandboxing
- **Implement Maximum Defense-in-Depth Security:** Keep security a top priority across the bundled node, WebAssembly contract/delegate boundary, browser UI, and storage—do **not** stop at only the protections named below.
- **Examples (Not a Limit):** Strict sandboxing between Freenet web UIs/delegates and private device data, zero plaintext secret/key storage, per-site/session isolation, anti-fingerprinting & tracker blocking, safe URL/intent handling, instant one-tap **Burn / Wipe Session** action alongside the global Emergency Kill Switch, etc... **Treat these strictly as examples—implement every real-world security and privacy defense appropriate for a hardened Freenet browser.**
