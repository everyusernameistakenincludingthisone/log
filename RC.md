# App Name
RC

# System Baseline
Follow all rules in `system-instruction.txt` (`https://github.com/everyusernameistakenincludingthisone/log/blob/main/system-instruction.txt`). Ask for its contents if inaccessible and do not continue without reading it.

# Purpose
Universal remote controller for everything—focused primarily on TV—along with extra features that make sense in this kind of app, etc...

# Architecture
Uses Android mainly as the sender and the other device as the receiver, with two-way support where needed.

## Bridges
- USB Type-C
- Wi-Fi and Hotspot
- Wi-Fi Aware
- Wi-Fi Direct
- Bluetooth
- NFC
- Internet (for input devices to connect to output devices)

## Input Types
- Mouse and Keyboard
- Trackpad
- Remote Controller (Swipe Touchpad by default, or D-Pad)
- Gamepad, Controller, and Joystick
- Drone Controller
- Remote Desktop

## Output Types
- Phones and Tablets `[Android, Linux]`
- Computers `[Linux, Android, Windows, Mac]`
- TVs `[Android TV / Google TV, Samsung Tizen, LG webOS]`
- Browsers on the above platforms `[Firefox, Chrome, Safari]`
- Drones

## Extras
- **FCast:** Follow the latest official FCast specification—send and receive everything supported on both sides inside the Android app (media, screen mirroring, live playback controls, etc...).
- **Torrent:** Standard clearnet BitTorrent.
- **I2P Torrent:** Uses external `i2pd` and `i2p java` routers.
- **mpv:** Built-in real `mpv` inside the app with every single feature `mpv` offers, plus options for Android Player and External Player. *(Explicit Exception: You do NOT need to follow an open SPECIFICATION for `mpv`. Except for `mpv`, EVERYTHING else in RC must strictly follow open SPECIFICATIONS.)*

# App-Specific Requirements

## Connectivity Matrix
1. Everything-to-Everything: Support every Input Type to every Output Type over every Bridge wherever supported by the governing SPECIFICATION (skip only combinations unsupported by the SPECIFICATION).

## Controller Mapping & Main UI
2. Fixed Non-Scrollable Controllers: Fit every controller and remote cleanly on a single fixed page without scrolling. Never remove options or features—optimize the layout and mapping instead.
3. Non-Intrusive Main Controller UI (Portrait & Landscape, No Separate Fullscreen Button): Do not hide this behind a separate "Fullscreen" button—build the main controller UI itself cleanly on a pure black background in **both Portrait and Landscape** (with automatic rotation plus the manual Orientation Toggle) so nothing gets in your way while using a controller:
   - Keep the active workspace empty of extra text or clutter so controls stay clear and out of the way.
   - Support unlocking any input to drag, reposition, and resize controls anywhere, then locking them again.
   - Save custom layouts permanently across app restarts in both orientations.
   - Allow swiping to switch between input types smoothly.
   - Keep editing/toolbar controls auto-hidden so they only appear when swiped, preventing accidental taps while using the controller.
4. Zero Wasted Mapping Space: Keep control areas clear of extra text and shrink UI bars in both portrait and landscape so maximum screen space goes to controls.
5. Reliable Keyboard & Default Remote: Set Swipe Touchpad as the default Remote mode, ensure the Keyboard input box works reliably, and prevent keys from overlapping in both portrait and landscape.

## In-App Guide & Settings Documentation
6. Plain-English Setup Guide: Include an in-app guide written for an everyday person (not a tech nerd) explaining how to use each input device, how to connect to each output device, which bridges each supports, and step-by-step instructions to connect each output device using each bridge. Keep technical terms confined to the Setup Guide and Specifications sections.
7. Settings Specification Matrix: At the end of Settings (extending the universal specification list), show which SPECIFICATION was used AND which inputs, outputs, and bridges use each SPECIFICATION.

## Torrents & I2P Isolation
8. Strict Clearnet/I2P Separation: Support both normal clearnet BitTorrent and I2P Torrent, kept strictly separated in the app. Use the official I2P SPECIFICATION for I2P Torrent—never route clearnet BitTorrent traffic through I2P and label it an I2P torrent.
9. External I2P Router Only: Do NOT embed an I2P router inside RC. Study `i2pd` and `i2p java` and build the app's I2P integration based on those routers.
10. Private / I2P-Only Toggle: Provide a Settings option to completely disable normal internet and clearnet BitTorrent so users who want I2P-only operation cannot accidentally use BitTorrent.

## Multimedia Center (FCast + mpv + Torrents)
11. Smart FCast Media Hub: Make the FCast UI a multimedia center for both sender and receiver that auto-scans device media, smartly categorizes movies, series, random videos, songs, albums, etc... (and everything else FCast supports), and integrates two-way with both BitTorrent and I2P Torrent.
12. Complete `mpv` + Unified QoL Playback: Implement every single feature of `mpv` for standalone playback (even without FCast), alongside Android Player and External Player choices, combining `mpv`, FCast, and both torrent engines with quality-of-life media center features, etc...
                                                                                              

                                                                                           
                                                                                           
