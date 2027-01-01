# AGENT.md — Master Index & Router

Global baseline rules and directory for all projects (`Android`, `Web`, `Desktop`, `Games`, etc...) in this repo.

## How to Use
1. Global Baseline: Apply Universal Rules + required category rules everywhere unless a project defines an explicit exception.
2. Mandatory Read: Using the directory below, read Universal Rules + matching category file(s) + target project file(s) and its grouped media/asset files. If inaccessible, ask for contents and stop.
3. Critical Thinking: Only implement features with a real-world use case for that specific software type (e.g., no AI/MCP in a password manager, etc...).
4. Scope Split: Project file = WHAT; instruction files = HOW.

## Category Files
| Category | Read When | GitHub Link |
| :--- | :--- | :--- |
| Universal Rules | Always | https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/universal.md |
| Android Baseline | Android / APKs | https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/android.md |
| Web / Wasm Baseline | Websites / Wasm / Web apps | https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/web.md |
| Games Baseline | Any game | https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/games.md |

## Projects

### RC
- **Required Categories:** `Universal` + `Android` *(include Reticulum Module if enabled)*
- **Core:** https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/rc/rc.md
- **Reticulum Module:** https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/rc/reticulum.md
- **Phone Ringtone Audio (Incoming Calls):** https://github.com/everyusernameistakenincludingthisone/log/blob/1c4625ba6dd35827e96525e46e67ada4937262a7/rc/cyberpunk_ringtone.mp3

### i2p Browser
- **Required Categories:** `Universal` + `Android`
- **Spec:** https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/i2p/i2p-browser.md

### Neon Runner
- **Required Categories:** `Universal` + `Web` + `Games`
- **Spec:** `[PUT GITHUB LINK HERE]`

### Personal Website (Agent.69)
- **Required Categories:** `Universal` + `Web`
- **Spec:** https://raw.githubusercontent.com/everyusernameistakenincludingthisone/log/refs/heads/main/web-personal/pages.md
- **Profile Image:** https://github.com/everyusernameistakenincludingthisone/log/blob/main/web-personal/mm.png
