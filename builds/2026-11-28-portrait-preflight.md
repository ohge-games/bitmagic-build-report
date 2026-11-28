# 28 Nov 2026: portrait-mobile pre-flight (before the theme)

**Goal:** prove a Bitmagic game can meet Slapjam 3's format (a mobile-portrait HTML5 game on itch.io) before the 48 hours start.

| Step | Command | Result | Time |
|---|---|---|---|
| Scaffold | `bitmagic init bitmagic-portrait-test --template standard-3d` | Game `YCV707TNY7M1` created; `pnpm install` failed (B3) | 33 s |
| Fix dependencies | `allowBuilds: esbuild: false`, then `pnpm install` | Installed | 1 s |
| Dev view | `bitmagic dev` (background) | http://localhost:3021/ | — |
| Go mobile | `primaryPlatform: mobile`, `mobileOrientation: portrait` | Two one-line edits | — |
| Phone verify | `bitmagic verify --platform mobile` | Passed: iPhone 14 portrait, WebGPU, 60 fps (host), 1 joystick and 6 buttons, no warnings | 2 min 20 s |
| Offline build | `bitmagic build --single-file` | `index.html`, 8.0 MB (2.7 MB gzip), licence notice included | 2 min 12 s |
| Phone check | Static server, 375×812 viewport | Start card, Play, joystick, jump; no console errors; 15 assets fetched from bitmagic.ai (B4) | — |

- **Sparks:** 0. No `judge`, no generation.
- **Kept:** nothing. The test game exists only to answer the format question.
- **Not tested:** frame rate on a real phone (the 60 fps is the desktop host), or an actual itch.io upload.
- **Allowance at the end:** untouched (0/300 per 5 h, 0/1,500 per week); purchased balance 4,815 sparks, not spent.
