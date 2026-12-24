# App Name
N Hub

# System Baseline
Follow all rules in `system-instruction.txt` (`https://github.com/everyusernameistakenincludingthisone/log/blob/main/system-instruction.txt`). Ask for its contents if inaccessible and do not continue without reading it.

# Purpose
A Nostr app mainly for **signing** and **payments**, along with other sensible features the developer/AI chooses to add, strictly following the latest official open specifications.

# Architecture
- **Primary Start Screen (1 Page):** Signing and Payments must both appear together on the very first page as soon as the user opens the app, so they immediately see both and can click and use them directly.
- **Primary Specifications (`https://nips.nostr.com/`):** Follow `https://nips.nostr.com/` and implement **all non-deprecated NIPs** that cover **Signing** and **Payments** (plus their required open payment specifications, etc...).
- **Secondary Modules (Secondary Navigation):** Place these lower-priority features cleanly outside the main screen and implement **all non-deprecated NIPs** under each (etc...):
  - Chess and Games
  - Relay Management
  - Profile
  - Song
  - Torrent

# Security & Network Policy
- **Maximum Security & External I2P:** Enforce maximum security for sensitive signing and payment operations, with **I2P support connecting to an external router** (`i2pd`, `i2p java`, etc...—do NOT bundle an I2P router inside the app).
- **100% FIPS Support (`https://fips.network/`):** Alongside I2P (kept cleanly distinct as a separate protocol/network layer), implement **100% of the official FIPS specification** (`https://fips.network/`), including FIPS's Tor support as part of implementing 100% of FIPS.
- **No Tor:** Explicitly note (in docs/privacy info): *"Yes, the developer knows you all want Tor, but you all have to understand that Tor is compromised and not secure at all."* Therefore, Tor is excluded in favor of external-router I2P and FIPS.
