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
| Universal Rules | Always | `universal.md` | https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/universal.md |
| Android Baseline | Android / APKs | `android.md` | https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/android.md |
| Web / Wasm Baseline | Websites / Wasm / Web apps | `web.md` | https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/web.md |
| Games Baseline | Any game | `games.md` | https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/games.md |

## Load Combos
- Android App: `universal.md` + `android.md`
- Web / Wasm App: `universal.md` + `web.md`
- Android Game: `universal.md` + `android.md` + `games.md`
- Web / Playables Game: `universal.md` + `web.md` + `games.md`
- Cross-Platform Game: `universal.md` + `android.md` + `web.md` + `games.md`

## Project Files
- RC: `[PUT GITHUB LINK HERE]`
- i2p Browser: `[PUT GITHUB LINK HERE]`
- Neon Runner: `[PUT GITHUB LINK HERE]`
- Personal Website: `[PUT GITHUB LINK HERE]`
