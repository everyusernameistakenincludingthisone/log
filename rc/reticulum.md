# RC — Reticulum Module

**Purpose:** Modular, decoupled Reticulum communication suite placed under `RC`'s `Extras → Hamburger Menu`.
**Anti-Spam & Live Ecosystem Research:** Before coding, search the internet for current real-world Reticulum ecosystem problems, developer warnings, and pitfalls that harm the mesh (announce floods, low-bandwidth link abuse, broken wire formats, etc...), verify that none of your behaviors are spammy, and fix/prevent all such issues upfront.

## Hamburger Menu
- `Chat (LXMF + LXST)` *(unified messaging and voice calling)*
- `Nomadnet`
- `Rrc`
- `PartyLine`
- `Radio` (`https://github.com/fr33n0w/radio-lxst`)
- `RetiBBS`
- `Announcement`
- `Network map`
- `Profile`
- `Settings` `[all non-menu settings go here]`

## Reticulum Module Requirements
1. **Modular & Removable:** Isolate Reticulum behind clean module/navigation boundaries so it can be cleanly removed or disabled without breaking RC Core or Multimedia Center.
2. **External Shared Instance Only (No Backend Tools):** Connect strictly via external Reticulum Shared Instance (no embedded router, interface manager, or backend-specific CLI/hardware tools like `rnstatus`/`rnodeconf`—those belong on the `Prns`/host side). Single unified Settings location for Shared Instance + Propagation controls.
3. **Identities (Why RC Can Have Them):** YES—RC manages local multi-identity `RNS.Identity` profiles (create/edit/switch/delete keeping ≥1/import/export, sync across modules), because the Shared Instance host owns interfaces/transport while clients own their `RNS.Identity` and `Destination` keys.
4. **100% Spec & Everyday Consumer UX:** Implement every setting & functionality from official open specs (treat named features strictly as examples, not a limit, `etc...`) in clean everyday UI (no raw hex/jargon outside Settings).
5. **Combined `Chat (LXMF + LXST)`:** Unified messenger + voice calling (encrypted threads, delivery methods, propagation servers CRUD/switch/import/export, edit/delete msgs & threads, dialer, contacts, call history, `Codec2`/`Opus`/`Raw`/etc..., call controls, inline text↔call switching, incoming call listener + looped custom incoming-call ringtone + vibration respecting Silent/Vibrate modes + Test Ringtone + app-wide Answer/Decline banner + instant ringtone stop on Answer/Decline/Hang Up/Busy/App Lock/Kill Switch/exit, preserve MessagePack integer map keys, restore contacts+threads+call history on import).
6. **NomadNet:** Native Micron `.mu` only (no HTML/JS/WebView); full browser parity (normal/private tabs, bookmarks, trust-pin key-change warning, offline pages, history, downloads, find, source view, node identity login, `.mu` import/export, etc...).
7. **Community, Audio & Discovery:**
   - `RRC`: host/join hubs, CRUD rooms, consistent room-name normalization, users, messages, search, etc...
   - `PartyLine`: host/browse/edit/announce/delete voice rooms, audio profiles, mute/deafen/PTT, etc...
   - `Radio (Radio-LXST)`: listen/broadcast (URL/local folder/mic), buffer/bitrate/volume/output (`speaker`, `Bluetooth`, `earpiece`, etc...), upload speed estimate, favorites, etc...
   - `RetiBBS`: host/add servers, CRUD boards/posts/single replies, pin posts, JSON + `.mu` import/export, etc...
   - `Announcement & Network Map`: filter announces, copy address, self-announce, prefill peers into Chat/modules, client-observed mesh graph/paths/links, etc...
8. **Anti-Spam & Ecosystem Protection (No Mesh Abuse):**
   - **Spam Detection & LXMF Stamps:** Check incoming messages, announces, RRC rooms, RetiBBS posts, and calls for spam/flooding; enforce LXMF delivery/peering Proof-of-Work stamps (`stamp_cost` / tickets), block/ignore lists, unknown-sender gating/quarantine, and size caps before auto-downloading attachments/resources.
   - **Zero Announce / Airtime Flooding:** Never auto-announce on startup, resume, reconnect, or tight timers—enforce strict announce cooldowns/rate limits and minimize unnecessary announced Destinations so low-bandwidth links (e.g., LoRa/RNode) are never choked.
   - **Bounded Retries & No Silent Routing:** Use conservative backoff on unreachable peers, path requests, and propagation syncs (no tight retry/poll loops), and never silently enable Transport Node or Propagation Server routing from the client.
   - **Real Wire Interop & Privacy Hygiene:** Verify all binary framing, signatures, and proofs against upstream `RNS`/`LXMF`/`LXST`/`NomadNet` reference implementations (test interoperability with real reference clients—never guess protocol encoding), and never leak online presence via automatic receipts/probes to unknown or blocked senders.
