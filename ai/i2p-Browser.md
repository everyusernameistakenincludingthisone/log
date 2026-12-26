# App Name
i2p Browser

# System Baseline
Follow all rules in `system-instruction.md` (`https://github.com/everyusernameistakenincludingthisone/log/blob/main/system-instruction.md`). Ask for its contents if inaccessible and do not continue without reading it.

# Purpose
A hardened, everyday consumer Android I2P browser built exclusively to surf `.i2p` sites—delivering all the modern browser features of Chrome and Firefox while connecting safely to an external I2P router.

# Core Architecture & UX
- **External I2P Router Only (Never Bundled):** Do NOT bundle or embed an I2P router inside the app. Connect cleanly to external Android/local I2P routers such as `i2pd`, `i2p java`, `I2pk`, etc... (auto-detecting standard local router proxy ports while allowing easy user configuration and a plain-English connection helper).
- **Strict `.i2p`-Only Fail-Closed Isolation:** Browse **only `.i2p` sites** (`.i2p` and `.b32.i2p`, plus optional user-allowed local router console). Strictly block clearnet domains, direct clearnet IP connections, and non-I2P URL schemes. If the external I2P router is offline or unreachable, **fail closed**—never silently fall back to normal internet.
- **Everyday Browser UX (Not a Tech-Nerd Tool):** Deliver the smooth, clean, non-intrusive consumer experience of Chrome or Firefox so normal users can browse effortlessly without wading through debug screens or protocol jargon.

# Complete Modern Browser Parity (Chrome & Firefox)
- **Implement Everything a Modern Browser Has:** Build **all** modern features expected in full mainstream browsers like **Chrome, Firefox, etc...** (adapted strictly for `.i2p` isolation)—do **not** limit yourself to just a few basic controls.
- **Examples (Not a Limit):** Smart `.i2p` address/search bar, router addressbook & jump-link resolution, tabs, private/incognito tabs, tab groups, pinned/reopened tabs, bookmarks, folders, reading list, offline saved pages, toggleable history, full download manager, in-app media/PDF/image viewing, reader mode, force-dark/page zoom, find in page, desktop-site toggle, per-site permissions, tracker/ad/script blocking, security presets, custom `.i2p` start page, QR link sharing/scanning, etc... **Treat these strictly as examples—implement every modern browser feature that genuinely works in a hardened `.i2p`-only browser.**

# Top-Priority Security & Zero-Leak Hardening
- **Implement Maximum Defense-in-Depth Security:** Keep security the #1 priority across the network stack, browser engine, storage, and UI—do **not** stop at only the protections named below. Identify and close **all** possible clearnet leaks, tracking channels, fingerprinting vectors, and browser exploit risks.
- **Examples (Not a Limit):** Strict network-stack proxy enforcement (blocking clearnet DNS leaks, WebRTC leaks, external CDNs/fonts/subresources, speculative prefetching, captive-portal pings, telemetry, unsafe external intent redirects, etc...), full anti-fingerprinting hardening (normalized headers, canvas/WebGL/audio/font/hardware/sensor restrictions, cache/storage partitioning, etc...), strict per-site/session isolation, encrypted local data, configurable security tiers, and an instant one-tap **Burn / Wipe Session** action alongside the global Emergency Kill Switch, etc... **Treat these strictly as examples—implement every real-world security and privacy defense appropriate for a maximum-security anonymous browser.**
