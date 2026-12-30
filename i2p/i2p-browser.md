# i2p Browser

**Purpose:** Hardened everyday consumer Android `.i2p`-only browser delivering full Chrome/Firefox parity via external I2P router.

## Architecture & UX
- **External Router Only (Never Bundled):** Never bundle/embed an I2P router; connect to external Android/local routers (`i2pd`, `i2p java`, `I2pk`, etc...), auto-detecting local proxy ports with easy user config + plain-English connection helper.
- **Strict `.i2p`-Only Fail-Closed Isolation:** Browse `.i2p` and `.b32.i2p` (+ optional user-allowed local router console) ONLY. Block clearnet domains, direct clearnet IPs, and non-I2P URL schemes. If router is offline/unreachable, **fail closed**—never fall back to normal internet.
- **Everyday Browser UX:** Smooth, clean, non-intrusive Chrome/Firefox UX without debug screens or protocol jargon.

## Complete Modern Browser Parity (Chrome & Firefox)
- Implement **all** modern features expected in **Chrome, Firefox, etc...** (adapted strictly for `.i2p` isolation)—do **not** stop at listed examples.
- **Examples (Not a Limit):** Smart `.i2p` address/search bar, router addressbook & jump-link resolution, tabs, private/incognito tabs, tab groups, pinned/reopened tabs, bookmarks, folders, reading list, offline saved pages, toggleable history, full download manager, in-app media/PDF/image viewing, reader mode, force-dark/page zoom, find in page, desktop-site toggle, per-site permissions, tracker/ad/script blocking, security presets, custom `.i2p` start page, QR link sharing/scanning, etc... **Treat these strictly as examples—implement every modern browser feature that works in a hardened `.i2p`-only browser.**

## Top-Priority Security & Zero-Leak Hardening
- Enforce maximum defense-in-depth security across network stack, browser engine, storage, and UI—identify and close **all** clearnet leaks, tracking channels, fingerprinting vectors, and exploit risks; do **not** stop at listed protections.
- **Examples (Not a Limit):** Network-stack proxy enforcement (block clearnet DNS leaks, WebRTC leaks, external CDNs/fonts/subresources, speculative prefetching, captive-portal pings, telemetry, unsafe external intent redirects, etc...), full anti-fingerprinting (normalized headers, canvas/WebGL/audio/font/hardware/sensor restrictions, cache/storage partitioning, etc...), strict per-site/session isolation, encrypted local data, configurable security tiers, and instant one-tap **Burn / Wipe Session** alongside global Emergency Kill Switch, etc... **Treat these strictly as examples—implement every real-world security/privacy defense for a max-security anonymous browser.**
