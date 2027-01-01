# Freenet Baseline (freenet.org)

**Required Build Skill:** Before coding, load and follow the official Freenet Agent Skills from `https://github.com/freenet/freenet-agent-skills` (`npx skills add freenet/freenet-agent-skills` or `/plugin marketplace add freenet/freenet-agent-skills`, or read the `SKILL.md` files directly from the repo):
- `dapp-builder` — design Freenet contracts, delegates, and UIs
- `local-dev` — run and test against a local Freenet node
- `live-upgrade` — publish contract and UI updates cleanly to live Freenet
- `ghostkey` — passwordless Ghostkey auth (where applicable)
- `freenet-core` — node internals/architecture reference (where needed)

1. **Modern Freenet Only (`freenet/freenet-core`):** Build exclusively for the new Rust/WebAssembly **Freenet** (`https://freenet.org/build/manual/`)—never legacy Java Freenet/Hyphanet. Before coding, read the Freenet Manual, the official skills above, and reference apps (`River`, `Delta`, `Atlas`, `freenet-git`, etc...).
2. **Choose Static vs App Pattern:**
   - **Static Sites:** Use pure static bundles published via `fdev website` when visitors do not write shared state.
   - **Decentralized Apps:** Split cleanly into **Contracts** + **Delegates** + **Web UI** with zero central servers.
3. **Contracts (Public Shared State — Rust → `wasm32`):** Implement public replicated state in Rust using `freenet-stdlib` Contract Interfaces (`freenet-scaffold` / idempotent commutative merge + summary/delta sync). Treat contracts as public and adversarial—**never** store private keys or secrets in contracts.
4. **Delegates (Local Private Trust Zone — WASM):** Store all private keys, identities, and sensitive user state inside sandboxed **Delegates** running in local Freenet Core (never inside UI memory or contracts). UIs and contracts must pass messages across the delegate boundary without reading raw secrets directly.
5. **Web UI & Node Gateway:** Build the frontend with `TypeScript + Vite` (`@freenetorg/freenet-stdlib`) or Rust `Dioxus` WASM, packaged inside a Freenet **Container Contract** and communicating strictly with the local Freenet node over its WebSocket API.
6. **Reproducible WASM Builds & Live Testing:** Commit each contract/delegate `Cargo.lock` and pinned `rust-toolchain.toml`, build with `--locked` in CI/releases for deterministic WASM bytes, and test end-to-end against a running local Freenet node.
