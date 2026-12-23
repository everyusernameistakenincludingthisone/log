# App Name
R Hub

# System Baseline
Follow all rules in `system-instruction.txt` (`https://github.com/everyusernameistakenincludingthisone/log/blob/main/system-instruction.txt`). Ask for its contents if inaccessible and do not continue without reading it.

# Purpose
An all-in-one app for everyday people (not tech nerds) that follows the latest official open specifications. Every screen must be actually useful and let people both create/host things and join/use them.

# Architecture
Backend: Prns (`https://reticulum.rs/`), supporting all official Prns interfaces.

## Hamburger Menu
- `Lxmf`
- `Lxst`
- `Nomadnet`
- `Rrc`
- `PartyLine`
- `Radio` (`https://github.com/fr33n0w/radio-lxst`)
- `RetiBBS`
- `Announcement`
- `Maps`
- `Tools`
- `Network map`
- `Profile`
- `Settings` `[all settings that does not go in hamburger menu options goes in settings]`

# App-Specific Requirements

## 1. Unified App & Clean Layout
1. Cross-Module Links: Connect everything together—call or open a map pin straight from a chat, message or call a pin from Maps, prefill peers from Announcements, etc...
2. Single Node Control Location: Keep one place for Shared Instance, Transport Node, and Propagation Node controls so nothing is repeated in two places.
3. No Proprietary UI Cloning: Do not clone app-only UI features from other apps (for example, do not add a Columba-style "Group Tracker" menu in Settings). Support only the real underlying open standards (like LXMF location telemetry fields inside LXMF and Maps, etc...).
4. Power-Mode Controls: Include `Fast`, `Balanced`, and `Battery Saver` toggles in the menu drawer and Android Quick Settings tile; in Battery Saver, slow down reconnect retries, pause animations, stop online map tile downloads, pause automatic interface list refreshes, etc...

## 2. Profiles, Interfaces & MeshChatX
5. Multi-Profile Identities: Let users create, edit, switch, delete (keeping at least one), import, and export multiple identity profiles encrypted with Android Keystore, updating all modules when switched.
6. Official Prns Interfaces: Support all official Prns interfaces with on/off switches, create/edit/delete, and standard config + JSON import/export, etc...
7. MeshChatX Directory: Fetch and auto-update the interface list from `https://meshchatx.com/interfaces` with a 1-tap Setup button that adds any interface to the user's setup.

## 3. LXMF & LXST (Linked + Separate)
8. Dedicated & Linked Screens: Give LXMF and LXST their own screens while linking them together (call from chat, text from dialer/calls/contacts, etc...).
9. LXMF Messaging: Support encrypted threads, delivery methods, multiple propagation (mail) servers (add/edit/delete/switch/import/export), edit/delete messages, delete threads, send/request LXMF location telemetry, etc...
10. LXST Telephony: Support direct dialer, contacts, call history (outgoing, incoming, missed), official voice quality profiles (`Codec2`, `Opus`, `Raw`, etc...), and active call controls (`mute`, `speaker`, `timer`, `hang up`, etc...).
11. Incoming Calls & Custom Ringtone: Listen for incoming call packets for the user's telephony address, play the bundled custom incoming-call ringtone on loop with vibration (respecting Silent/Vibrate phone modes), show Answer/Decline on the LXST screen and as a banner anywhere in the app, add a Test ringtone button in LXST, and stop the ringtone immediately on Answer, Decline, Hang Up, Busy, App Lock, Kill Switch, or exit.
12. Wire & Backup Compatibility: Preserve integer map keys in binary MessagePack payloads for real protocol compatibility, and ensure LXST import restores both contacts and call history.

## 4. NomadNet Browser (Native Micron)
13. Native `.mu` Only: Render Micron (`.mu`) natively—no HTML, no JavaScript, and no WebView anywhere in the app.
14. Full Browser Features: Include regular and private tabs, address bar, back/forward, reload, home, bookmarks, trust pins (warn if a site's key changes), history, offline saved pages, downloads, find in page, source view, fullscreen, high-contrast/font scaling, node identity login, `.mu` file import/export, etc...

## 5. Community, Media, Maps & Tools (Create, Edit, Delete, Search, Import & Export Everywhere)
15. RRC: Create/host hubs or add remote ones, create/join/edit/delete rooms, clean room names consistently everywhere, see users, send/delete/clear messages, search, import/export, etc...
16. PartyLine: Browse, create, host, edit, announce, and delete group voice rooms; audio profiles, mute/deafen/push-to-talk switches, search, import/export, etc...
17. Radio (`Radio-LXST`): Listen to or broadcast stations (stream URL, local music folder, live mic/input, etc...), control buffer/bitrate/volume/output (`speaker`, `Bluetooth`, `earpiece`, etc...), estimate upload speed, favorites, import/export, etc...
18. RetiBBS: Create/host or add servers, create/edit/delete boards, posts, and single replies, pin posts, search, import/export JSON and `.mu`, etc...
19. Announcement & Network Map: Search/filter live announces, copy addresses, broadcast your announce, and view live mesh graph, paths, links, traffic stats, etc...
20. Maps: Pinch-to-zoom, pan, double-tap zoom, tap pins on the map, search, show live distance and compass direction from your latest self pin to any selected pin, import/export GeoJSON & `geo:` pins, send/request LXMF telemetry, etc... Support offline MBTiles (validate `tiles` table, keep inside private app folder, delete file when removed, clean up failed partial copies) and online HTTPS tiles (retry failed tiles when leaving Battery Saver, keep old zoom tiles visible while panning so the map never flashes blank, etc...).
21. Tools: Make all built-in Prns tools work (`rnstatus`, `rnpath`, `rnprobe`, `rncp`, `rnx`, `rnid`, `rnodeconf`, config preview/export, etc...) with search and command history.
