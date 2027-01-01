# prns Phone

**Purpose:** Android Reticulum node and **Shared Instance host** built on **`Prns` (`https://reticulum.rs/`)** so other apps on the phone (such as `RC`) and external peers can connect through one standard, reliable Reticulum Shared Instance—made simple for everyday people while keeping 100% specification compliance.

## Core Engine & Shared Instance Host
- **Real `Prns` Backend (`https://github.com/KenAKAFrosty/Prns`):** Build directly against the real **Prns Rust core** compiled for ARMv8 (`arm64-v8a`) via `Prns`'s native Kotlin/Java/Android bindings (`prnsd` / Rust engine—never ship a fake shell or stub). Configure GitHub Actions with Rust + Android NDK (`aarch64-linux-android` + modern Android SDK without legacy `tools` packages) so CI builds the real native `.so` cleanly.
- **Shared Instance Server for Other Apps:** Run a persistent Android Foreground Service hosting a standard Reticulum Shared Instance (local TCP `37428`, control port `37429`, Unix domain/abstract socket) so any local Reticulum client app (`RC`, NomadNet/LXMF clients, etc...) connects out of the box—showing live connected client count, simple Start/Stop controls, and optional Transport Node toggle (off by default to prevent accidental bad mesh routing).
- **Mesh & Loop Safety:** Prevent loopback self-connections, filter self-multicast echo packets, bound background retries cleanly, and terminate external child/pipe processes cleanly on stop.

## Official `Prns` Interfaces (100% Spec Parity, Hot-Swappable)
Inspect `https://reticulum.rs/` and `https://github.com/KenAKAFrosty/Prns` and implement **100% of official `Prns` interfaces** (hot-swappable without restarting the node):
- **Proximity & Local:** `Wi-Fi Auto-interface` (multicast, mDNS, gateway rendezvous), `Bluetooth LE Auto-interface`, `ESP-NOW`, `LoRa`, `USB Auto-interface`.
- **Wires & Packet Radio:** `Serial`, `KISS`, `AX.25`, `RNode` (USB OTG / serial / BLE discovery).
- **Routed IP & Mesh:** `TCP Client`, `TCP Server`, `UDP`, `WebSocket`, `Backbone`, plus any additional official `Prns` interfaces (`I2P`, `Pipe`, etc...).
- **Everyday Consumer UI:** Simple plain-English interface setup, safe defaults, and 1-tap toggles for normal users—keep baud rates, hex, MTU, and radio tuning tucked inside collapsible **Advanced** sections. Support standard `.ini`/`.toml` Reticulum config + JSON import/export, live peer/announce discovery, and an optional expandable packet inspector.

## Built-In `Prns` Tools (Wired to Real Backend)
Implement all built-in `Prns`/Reticulum tools directly against the live `Prns` engine and control port (never mocked), wrapped in clean, approachable UI for regular users:
- `prnsd` (daemon/service status, live metrics, config reload)
- `rnstatus` (interface/link status + `--json` share/copy)
- `rnpath` (path lookup, path request packets, drop path)
- `rnprobe` (connectivity probe)
- `rnid` (identity/destination hashes, sign & verify)
- `rncp` (MTU-safe chunked file copy)
- `rnx` / `rnsh` (remote command/shell execution)
- Plus any additional official `Prns` tools (`Hopspot` radio-board flashing tools via USB OTG/Web flasher specs where applicable, etc...).
