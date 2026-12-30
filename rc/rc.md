# RC

**Purpose:** Universal remote controller (TV-focused) + integrated multimedia center + modular Reticulum suite, etc...

## Architecture
Sender: Android mainly (two-way where needed).
- **Bridges:**
  - Hardware: `USB Type-C`, `Wi-Fi and Hotspot`, `Wi-Fi Aware`, `Wi-Fi Direct`, `Bluetooth`, `NFC`, `IR Blaster / Infrared`
  - Software: `Internet (for input devices to connect to output devices)`, `Remote Desktop`
- **Inputs:** `Mouse and Keyboard`, `Trackpad`, `Remote Controller (Swipe Touchpad default, or D-Pad)`, `Gamepad, Controller, and Joystick`, `Drone Controller`
- **Outputs:** `Phones & Tablets [Android, Linux]`, `Computers [Linux, Android, Windows, Mac]`, `TVs [Android TV / Google TV, Samsung Tizen, LG webOS]`, `Browsers [Firefox, Chrome, Safari]`, `Drones`
- **Extras:**
  - `FCast`: latest official spec, 2-way send/receive (media, screen mirror, live controls, etc...).
  - `Additional Casting Protocols (Max 3)`: up to 3 (max) popular, mature open protocols/SPECIFICATIONS besides FCast.
  - `Torrent`: clearnet BitTorrent.
  - `I2P Torrent`: external `i2pd` / `i2p java`.
  - `mpv`: built-in real `mpv` (all features) + Android Player and External Player. *(Exception to Universal Rule #3: `mpv` exempt from open-spec rule; everything else strict open specs.)*
  - `File Manager`: modern, feature-packed file manager.
  - `Zip & Archive Extractor`: full overall zip + split/multi-part zip combiner.
  - `Hamburger Menu (Modular Reticulum)`: Defined in the separate modular Reticulum file (`reticulum.md`).

## RC Core Requirements
1. **Matrix:** Support every Input → every Output over every Bridge allowed by governing specs.
2. **Fixed Non-Scrollable Controllers:** Fit every controller on 1 non-scrollable page without removing options/features.
3. **Pure-Black Non-Intrusive Main Controller UI (Portrait & Landscape, No Separate Fullscreen Button):** No extra text/clutter, minimal bars, unlock/drag/resize/lock controls, persist layouts across restarts in both orientations, swipe to switch inputs, auto-hide edit bar until swiped.
4. **Remote & Keyboard:** Swipe Touchpad default Remote; reliable non-overlapping Keyboard in Portrait & Landscape.
5. **Guide & Spec Matrix:** Extend Universal Guide (#7) with how to use inputs, supported bridges, and step-by-step output+bridge setup; extend Settings spec list (#6) with which inputs, outputs, and bridges use each spec.
6. **Torrent & I2P Isolation:** Separate clearnet BitTorrent and I2P Torrent strictly (I2P spec only—never route BitTorrent over I2P as I2P torrent); study `i2pd`/`i2p java`; Settings `Private / I2P-Only` toggle disabling normal internet + clearnet BitTorrent completely.
7. **Unified Multimedia Center:** Deeply fuse `FCast`, `Additional Casting Protocols (Max 3)`, `mpv` (all features + Android Player and External Player), `BitTorrent`, `I2P Torrent`, `File Manager`, and `Overall + Split-Zip Extractor` into one another:
   - Auto-scan & smart-categorize media (`movies`, `series`, `random videos`, `songs`, `albums`, etc... + everything casting protocols support) 2-way across local files, torrents, and extracted archives.
   - Inside File Manager, directly trigger `mpv`/Android/External playback, FCast/additional casting, archive creation/extraction, or torrent management/seeding (and vice versa from media/casting/torrent screens).
   - Full overall zip/archive support (`.zip`, `.7z`, `.tar`, `.rar`, create/inspect/verify/extract) with specific focus on combining & extracting multi-part/split archives (`.z01`/`.z02`+`.zip`, `.zip.001`, `.7z.001`, `.part1`, etc...).
