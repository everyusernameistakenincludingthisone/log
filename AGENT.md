# AGENT.md — Master Index & Router

Global baseline rules and file directory for all projects (`Android`, `Web`, `Desktop`, `Games`, etc...).

## How to Use
1. Global Baseline: Apply `universal.md` + required category file(s) everywhere unless the project file defines an explicit exception.
2. Mandatory Read: Using the tables below, read `universal.md` + the matching category file(s) + the target project file (and any paired module/asset files). If inaccessible, ask for contents and stop.
3. Critical Thinking: Only implement features with a real-world use case for that specific software type (e.g., no AI/MCP in a password manager, etc...).
4. Scope Split: Project file = WHAT; instruction files = HOW.

## Category Files
| Category | Read When | File | GitHub Link |
| :--- | :--- | :--- | :--- |
| Universal Rules | Always | `universal.md` | https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/universal.md |
| Android Baseline | Android / APKs | `android.md` | https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/android.md |
| Web / Wasm Baseline | Websites / Wasm / Web apps | `web.md` | https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/web.md |
| Games Baseline | Any game | `games.md` | https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/games.md |

## Project Files
| Project | Required Categories | File | GitHub Link |
| :--- | :--- | :--- | :--- |
| RC (Core) | `universal.md` + `android.md` (+ `reticulum.md` if enabled) | `rc.md` | https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/rc/rc.md |
| RC — Reticulum Module | `universal.md` + `android.md` + `rc.md` | `reticulum.md` | https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/rc/reticulum.md |
| i2p Browser | `universal.md` + `android.md` | `i2p-browser.md` | https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/i2p/i2p-browser.md |
| Neon Runner | `universal.md` + `web.md` + `games.md` | `neon-runner.md` | `[PUT GITHUB LINK HERE]` |
| Personal Website (Agent.69) | `universal.md` + `web.md` | `pages.md` | https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/web-personal/pages.md |

## Asset Files
| Asset | Used By | File | GitHub Link |
| :--- | :--- | :--- | :--- |
| Phone Ringtone Audio (Incoming Calls) | `reticulum.md` (`RC`) | `cyberpunk_ringtone.mp3` | https://github.com/everyusernameistakenincludingthisone/log/blob/1c4625ba6dd35827e96525e46e67ada4937262a7/rc/cyberpunk_ringtone.mp3 |
| Profile Image (Agent.69) | `personal-website.md` | `mm.png` | https://github.com/everyusernameistakenincludingthisone/log/blob/main/web-personal/mm.png |
