---
edition: Second edition (pre-jam pre-flight)
---
## Current state
- **Pre-flight done (28 Nov, before the theme).** A throwaway game (`standard-3d` template, `primaryPlatform: mobile`, `mobileOrientation: portrait`) passed `bitmagic verify --platform mobile`, and its `build --single-file` output ran in a 375×812 phone viewport from a plain static server: start card, Play, joystick, jump button, 60 fps on the host. No sparks spent.
- **Slapjam 3 rules read:** a mobile-portrait HTML5 game on itch.io, 48 hours (15:00 UTC 28 Nov to 15:00 UTC 30 Nov), judged on Fun, Visual Appeal and Theme Following. Any AI tools and any HTML5 engine are allowed, so a Bitmagic entry qualifies.
- **Critical test, planned:** the engine's client-side multiplayer against the creator's own Cloudflare Durable Object.
- **Next:** the theme, then `bitmagic init` for the real entry.

## Index
| ID | Severity | Title | Status |
|---|---|---|---|
| B3 | Medium | `bitmagic init` leaves the project without dependencies under pnpm 11 | Open |
| B4 | Medium | `build --single-file` still loads every template asset from bitmagic.ai at runtime | Open |

## B3. `bitmagic init` leaves the project without dependencies under pnpm 11
**Medium. Why: confirmed.**

- **Who:** A creator, or their agent, on a current pnpm.
- **What:** `init` scaffolded the game, then `pnpm install` failed with `ERR_PNPM_IGNORED_BUILDS` (esbuild's build script). The template's `package.json` lists esbuild under `pnpm.ignoredBuiltDependencies`, but pnpm 11.25 wrote `allowBuilds: esbuild: set this to true or false` into `pnpm-workspace.yaml` and refused to finish. `init` reported it as a warning ("only its dependencies are missing"), so a hurried agent can carry on into `dev` with no `node_modules`.
- **When:** 28 Nov 2026, pre-flight; first command of the session.
- **Where:** `bitmagic init` (CLI 0.1.92), pnpm 11.25.0, Windows 11.
- **Why:** pnpm 11 makes an undecided build script an error; the template only states the older ignore list.
- **Impact:** Two minutes here. For a newcomer, a project that will not run, with a fix (`pnpm approve-builds`) that is interactive and cannot be run by an agent.
- **Mitigation:** Set `esbuild: false` under `allowBuilds` in `pnpm-workspace.yaml`, then `pnpm install`: it finished in under a second.
- **Suggested fix:** Ship `pnpm-workspace.yaml` with `allowBuilds: { esbuild: false }` (or true) in the templates, and make a failed install a non-zero exit from `init`.

## B4. `build --single-file` still loads every template asset from bitmagic.ai at runtime
**Medium. Why: confirmed.**

- **Who:** A creator shipping to itch.io or any host other than bitmagic.ai, where the build has to keep working for a judging period.
- **What:** The help text says `--single-file` inlines "three.js, Rapier and the other CDN packages ... so it runs with no network". The 8.0 MB file does inline the code, but the running game fetched 15 assets from `bitmagic.ai/external-assets/` (start-screen image, block texture, skybox, six voxel props, the base character and five animation GLBs), plus Google Fonts. Offline it would not run as built.
- **When:** 28 Nov 2026, pre-flight.
- **Where:** `bitmagic build --single-file`; asset URLs in `src/work/world.json` and the engine's defaults.
- **Why:** Only npm packages are inlined; asset URLs are left as they are.
- **Impact:** For a jam the build works (bitmagic.ai sends `Access-Control-Allow-Origin: *` with year-long caching), but the entry depends on Bitmagic's hosting through the rating period and after, and it is not clear whether generated assets stay served if the subscription ends.
- **Mitigation:** Accept the dependency for the jam; for a self-contained build, copy the assets into the bundle and rewrite the URLs by hand.
- **Suggested fix:** A `--bundle-assets` option (or make `--single-file` do it) that downloads every referenced asset into the build, and a clear note in `build --help` about which hosts the output still calls.

## What worked {append}
- **Mobile verify:** `bitmagic verify --platform mobile` emulated an iPhone 14 in portrait (390×664, DPR 3), booted on WebGPU, counted the touch controls (1 joystick, 6 buttons) and left a phone screenshot, in 2 min 20 s, with no failures and no warnings.
- **Portrait is two settings:** `"primaryPlatform": "mobile"` in `game.json` and `"mobileOrientation": "portrait"` in `world.json`; the touch joystick and buttons came for free.
- **Licence notice in every build:** the single-file build already carries "Copyright Bitmagic Oy (https://bitmagic.ai)", so an itch.io upload needs no manual notice.
- **The single-file build ran from a plain static server** in a phone viewport with no console errors: start card, Play, character, joystick, jump.

## Changelog
- **28 Nov 2026 (second edition, pre-flight):** the portrait-mobile pre-flight on a throwaway game; B3–B4 added; four items added to What worked; Slapjam 3 rules in Current state.
