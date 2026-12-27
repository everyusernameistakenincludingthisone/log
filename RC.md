# App Name
RC

# System Baseline
Follow all rules in `system-instruction.md` (`https://github.com/everyusernameistakenincludingthisone/log/blob/main/system-instruction.md`). Ask for its contents if inaccessible and do not continue without reading it.

# Purpose
Universal remote controller for everything—focused primarily on TV—along with an integrated multimedia center and a modular Reticulum communication suite, etc...

# Architecture
Uses Android mainly as the sender and the other device as the receiver, with two-way support where needed.

## Bridges
- Hardware
  - USB Type-C
  - Wi-Fi and Hotspot
  - Wi-Fi Aware
  - Wi-Fi Direct
  - Bluetooth
  - NFC
  - IR Blaster / Infrared
- Software
  - Internet (for input devices to connect to output devices)
  - Remote Desktop

## Input Types
- Mouse and Keyboard
- Trackpad
- Remote Controller (Swipe Touchpad by default, or D-Pad)
- Gamepad, Controller, and Joystick
- Drone Controller

## Output Types
- Phones and Tablets `[Android, Linux]`
- Computers `[Linux, Android, Windows, Mac]`
- TVs `[Android TV / Google TV, Samsung Tizen, LG webOS]`
- Browsers on the above platforms `[Firefox, Chrome, Safari]`
- Drones

## Extras
- **FCast:** Follow the latest official FCast specification—send and receive everything supported on both sides inside the Android app (media, screen mirroring, live playback controls, etc...).
- **Additional Media / Casting Protocols (Max 3):** Other than FCast, implement up to a maximum of 3 (3 or fewer) of the most popular, mature, and widely used protocols and SPECIFICATIONS.
- **Torrent:** Standard clearnet BitTorrent.
- **I2P Torrent:** Uses external `i2pd` and `i2p java` routers.
- **mpv:** Built-in real `mpv` inside the app with every single feature `mpv` offers, plus options for Android Player and External Player. *(Explicit Exception to `system-instruction.md` #3: You do NOT need to follow an open SPECIFICATION for `mpv`. Except for `mpv`, EVERYTHING else in RC must strictly follow open SPECIFICATIONS.)*
- **File Manager:** Modern, full-featured, feature-packed file manager.
- **Zip & Archive Extractor:** Full-featured zip/archive extractor implementing overall zip functionality plus a dedicated focus on combining and extracting multi-part/split zip files that together form one single zip/archive.
- **Hamburger Menu (Modular Reticulum Suite):**
  - `Chat (LXMF + LXST)` *(unified messaging and voice calling)*
  - `Nomadnet`
  - `Rrc`
  - `PartyLine`
  - `Radio` (`https://github.com/fr33n0w/radio-lxst`)
  - `RetiBBS`
  - `Announcement`
  - `Network map`
  - `Profile`
  - `Settings` `[all settings that do not go in hamburger menu options go in settings]`

---

# App-Specific Requirements

## Part A: RC Core Requirements

### Connectivity Matrix
1. Everything-to-Everything: Support every Input Type to every Output Type over every Bridge wherever supported by the governing SPECIFICATION (skip only combinations unsupported by the SPECIFICATION).

### Controller Mapping & Main UI
2. Fixed Non-Scrollable Controllers: Fit every controller and remote cleanly on a single fixed page without scrolling. Never remove options or features—optimize the layout and mapping instead.
3. Non-Intrusive Main Controller UI (No Separate Fullscreen Button): Do not hide this behind a separate "Fullscreen" button—build the main controller UI itself cleanly on a pure black background in both Portrait and Landscape so nothing gets in your way while using a controller:
   - Keep control and mapping areas empty of extra text or clutter and shrink UI bars so maximum screen space goes to controls.
   - Support unlocking any input to drag, reposition, and resize controls anywhere, then locking them again.
   - Save custom layouts permanently across app restarts in both orientations.
   - Allow swiping to switch between input types smoothly.
   - Keep editing/toolbar controls auto-hidden so they only appear when swiped, preventing accidental taps while using the controller.
4. Reliable Keyboard & Default Remote: Set Swipe Touchpad as the default Remote mode, ensure the Keyboard input box works reliably, and prevent keys from overlapping in both portrait and landscape.

### In-App Guide & Settings Documentation
5. RC Setup Guide Extension: Extending `system-instruction.md` #7, explain how to use each input device, how to connect to each output device, which bridges each supports, and step-by-step instructions to connect each output device using each bridge.
6. Settings Specification Matrix: Extending `system-instruction.md` #6 at the end of Settings, show which SPECIFICATION was used AND which specific inputs, outputs, and bridges use each SPECIFICATION.

### Torrents & I2P Isolation
7. Strict Clearnet/I2P Separation: Extending `system-instruction.md` #27, keep clearnet BitTorrent and I2P Torrent strictly separated in the app, using the official I2P SPECIFICATION for I2P Torrent—never route clearnet BitTorrent traffic through I2P and label it an I2P torrent.
8. External Router Reference: Extending `system-instruction.md` #27, study `i2pd` and `i2p java` and base RC's external I2P integration on those routers.
9. Private / I2P-Only Toggle: Provide a Settings option to completely disable normal clearnet internet and clearnet BitTorrent so users who want I2P-only operation cannot accidentally use BitTorrent.

### Unified Multimedia Center
10. Deeply Integrated Multimedia Center (`FCast` + `Additional Media / Casting Protocols (Max 3)` + `mpv` + Torrents + File Manager + Overall & Split-Zip Extractor): Integrate **FCast**, **Additional Media / Casting Protocols (Max 3)** (3 or fewer of the most popular, mature, widely used open protocols and SPECIFICATIONS besides FCast), built-in **`mpv`**, **BitTorrent**, **I2P Torrent**, **File Manager**, and **Overall + Split-Zip Extractor** into **one single unified multimedia center** where every feature works directly inside the others (per `system-instruction.md` #5) rather than sitting as isolated tools:
    - **Auto-Scanned & Smartly Categorized Hub:** Auto-scan local storage, torrent downloads, and extracted archives into unified categories (`movies`, `series`, `random videos`, `songs`, `albums`, etc... and everything FCast / the additional max-3 casting protocols support) for both sending and receiving.
    - **Unified Cross-Feature Actions:** Directly inside the **File Manager**, provide integrated actions to play with built-in **`mpv`** (supporting every single `mpv` feature, plus Android Player and External Player choices), cast via **FCast or the Additional Media / Casting Protocols (Max 3)**, extract or create archives, or manage/seed via **BitTorrent / I2P Torrent**—and inversely let media, casting, and torrent screens jump directly into file management and archive extraction.
    - **Overall + Multi-Part Split-Zip Focus:** Implement full zip/archive functionality (standard `.zip`, `.7z`, `.tar`, `.rar`, etc... creation, inspection, verification, extraction) while specifically solving the **multi-part / split-zip problem**—where separate zip parts belong together to form 1 combined zip/archive (`.z01`/`.z02` + `.zip`, `.zip.001`/`.zip.002`, `.7z.001`, `.part1`, etc...)—so split archives combine and extract reliably.

---

## Part B: Reticulum Module Requirements (Decoupled & Easily Removable)

### Architecture, Shared Instance & Identities
11. Modular & Removable Integration: Isolate the entire Reticulum subsystem behind clean module and navigation boundaries so Reticulum can be cleanly disabled or removed from RC without breaking RC Core or the Multimedia Center.
12. External Shared Instance Only (No Backend Tools): Connect to the Reticulum network **only** via an external **Reticulum Shared Instance** (do NOT embed a Reticulum daemon, interface manager, or backend-dependent CLI/hardware tools like `rnstatus`/`rnodeconf` inside RC, as those depend on the host backend—Python `rnsd` vs `Prns`—and belong on the `Prns`/host side). Keep Shared Instance and Propagation Node connection controls in one single unified location in Settings.
13. Local Multi-Identity Support (Why RC Can Have Identities): **YES—RC can and should manage its own multiple Identities.** In Reticulum's architecture, the external Shared Instance provider owns the network interfaces and packet routing transport, while each connected client app (`RC`) creates, holds, switches, deletes (keeping at least one), imports, and exports its own local `RNS.Identity` keys and `Destination`s over that shared instance. Switching active identities in RC must update all Reticulum modules cleanly.
14. 100% Open Specification Parity & Everyday Consumer UX: For every Reticulum module below, follow the latest official open specifications 100% and implement **every setting and every functionality** offered by those specifications (treat named features strictly as examples, not a limit). Present every module like a clean, everyday app for normal people—never dump raw hex, technical protocol codes, or developer jargon outside Settings.

### Reticulum Modules
15. Combined Chat App (`LXMF + LXST`): Deeply combine/mix **LXMF** and **LXST** into one cohesive chatting and calling app (like a modern messenger rather than two disconnected utilities):
    - **Unified Conversations, Contacts & Calls:** Encrypted chat threads, delivery methods, multiple propagation (mail) servers (add, edit, delete, switch, import/export), edit/delete messages, delete threads, direct dialer, contacts, call history (outgoing, incoming, missed), official voice quality profiles (`Codec2`, `Opus`, `Raw`, etc...), active call controls (`mute`, `speaker`, `timer`, `hang up`, etc...), and seamless switching between texting and calling inside the same chat/contact flow.
    - **Incoming Calls & Bundled Custom Ringtone:** Listen for incoming call packets for the user's telephony address, loop the bundled custom incoming-call ringtone with vibration (respecting Silent/Vibrate phone modes), show Answer/Decline inside the Chat/Call UI and as an app-wide banner, include a Test Ringtone button, and stop ringtone playback immediately on Answer, Decline, Hang Up, Busy, App Lock, Kill Switch, or exit.
    - **Protocol & Backup Integrity:** Preserve integer map keys in binary MessagePack payloads for real wire compatibility, and ensure backups restore contacts, threads, and call history cleanly.
16. NomadNet Browser (Native Micron `.mu` Only): Render Micron (`.mu`) natively—zero HTML, zero JavaScript, and zero WebView. Support full browser parity (regular and private tabs, address bar, navigation controls, bookmarks, trust pins warning on key changes, history, offline saved pages, downloads, find in page, source view, node identity login, `.mu` import/export, etc...).
17. Community, Audio & Mesh Discovery:
    - **RRC:** Host hubs or add remote ones, create/join/edit/delete rooms, normalize room names consistently everywhere, participant lists, send/delete/clear messages, search, etc...
    - **PartyLine:** Browse, create, host, edit, announce, and delete group voice rooms; audio profiles, mute/deafen/push-to-talk, search, etc...
    - **Radio (`Radio-LXST`):** Listen to or broadcast stations (stream URL, local music folder, live mic/input, etc...), control buffer/bitrate/volume/output (`speaker`, `Bluetooth`, `earpiece`, etc...), estimate upload speed, favorites, etc...
    - **RetiBBS:** Host or add servers, create/edit/delete boards, posts, and single replies, pin posts, search, JSON and `.mu` import/export, etc...
    - **Announcement & Network Map:** Search/filter live announces, copy addresses, broadcast self-announce, prefill peers straight into Chat/other modules, and view live client-observed mesh graph, paths, and links, etc...
