# AGENT.md — Instruction Router

Global baseline rules for all projects (Android, Web, Desktop, Games, etc...).

## How to Use
1. Global Baseline: Apply everywhere unless a project file defines an explicit exception.
2. Mandatory Read: Read `universal.md` + matching platform/category file(s) + project file. If inaccessible, ask for contents and stop.
3. Critical Thinking: Only implement features with a real-world use case for that specific software type (e.g., no AI/MCP in a password manager, etc...).
4. Scope Split: Project file = WHAT; instruction files = HOW.

## Category Files
| Category | Read When | File | GitHub Link |
| :--- | :--- | :--- | :--- |
| Universal Rules | Always | `universal.md` | `[PUT GITHUB LINK HERE]` |
| Android Baseline | Android / APKs | `android.md` | `[PUT GITHUB LINK HERE]` |
| Web / Wasm Baseline | Websites / Wasm / Web apps | `web.md` | `[PUT GITHUB LINK HERE]` |
| Games Baseline | Any game | `games.md` | `[PUT GITHUB LINK HERE]` |

## Load Combos
- Android App: `universal.md` + `android.md`
- Web / Wasm App: `universal.md` + `web.md`
- Android Game: `universal.md` + `android.md` + `games.md`
- Web / Playables Game: `universal.md` + `web.md` + `games.md`
- Cross-Platform Game: `universal.md` + `android.md` + `web.md` + `games.md`

## Project Files
- RC: `[PUT GITHUB LINK HERE]`
- i2p Browser: `[PUT GITHUB LINK HERE]`
- Freesurf: `[PUT GITHUB LINK HERE]`
- Neon Runner: `[PUT GITHUB LINK HERE]`
- Personal Website: `[PUT GITHUB LINK HERE]`
- N Hub: `[PUT GITHUB LINK HERE]`
- I2pk: `[PUT GITHUB LINK HERE]`
