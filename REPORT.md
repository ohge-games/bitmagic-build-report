---
title: Bitmagic GDK Build Report
h1: Building a jam game with the Bitmagic GDK: what worked, what broke, what it cost
edition: Second edition (pre-jam pre-flight)
subject: A Slapjam 3 entry built entirely with the Bitmagic GDK, driven by Claude Code, as a test of whether Bitmagic Pro is worth keeping
updated: 28 Nov 2026
facts:
  - Studio: Salty Tug (creator plus Claude Code as the building agent)
  - Jam: Slapjam 3 (starts 28 Nov 2026)
  - Agent: Claude Code (Claude Opus 5.5), the creator's own subscription
  - GDK: bitmagic CLI 0.1.92 (updated from 0.1.61), engine 3.1355
  - Plan: Bitmagic Pro (300 sparks per 5 hours, 1,500 per week), plus a purchased balance of 4,815 sparks
  - Target: bitmagic.ai and an itch.io HTML5 build
footer: Compiled by Claude (Opus 5.5), the agent driving the build, from the CLI output, the engine source and docs, and the creator's playtests. Entries are written as things happen, not reconstructed afterwards.
---
# Bitmagic GDK build report

A log of building one game, start to finish, with the Bitmagic GDK. The brief is to push the platform as hard as it will go: forged levels, generated characters, props, vehicles, skyboxes, music, cover art and trailer, the engine's strongest graphics features, and as many of its ready-made systems as the jam theme allows. The creator has made comparable games in plain three.js, Unity and other AI builders, so each entry is judged against doing the same work without Bitmagic. Problems use the 5W format (Who / What / When / Where / Why, then impact, mitigation and suggested fix), with IDs B1, B2… Things that worked, and what every paid job cost, are logged in their own sections below the cards.

## Current state {#state}
- **Pre-flight done (28 Nov, before the theme).** A throwaway game (`standard-3d` template, `primaryPlatform: mobile`, `mobileOrientation: portrait`) passed `bitmagic verify --platform mobile`, and its `build --single-file` output ran in a 375×812 phone viewport from a plain static server: start card, Play, joystick, jump button, 60 fps on the host. No sparks spent.
- **Slapjam 3 rules read:** a mobile-portrait HTML5 game on itch.io, 48 hours (15:00 UTC 28 Nov to 15:00 UTC 30 Nov), judged on Fun, Visual Appeal and Theme Following. Any AI tools and any HTML5 engine are allowed, so a Bitmagic entry qualifies.
- **Critical test, planned:** the engine's client-side multiplayer against the creator's own Cloudflare Durable Object.
- **Next:** the theme, then `bitmagic init` for the real entry.

## Index

| ID | Severity | Title | Status |
|---|---|---|---|
| B1 | Low | The engine docs can only be read after `bitmagic init` has created a game on the account | Open |
| B2 | Low | The CLI never shows the purchased spark balance | Open |
| B3 | Medium | `bitmagic init` leaves the project without dependencies under pnpm 11 | Open |
| B4 | Medium | `build --single-file` still loads every template asset from bitmagic.ai at runtime | Open |

---

## B1. The engine docs can only be read after `bitmagic init` has created a game on the account
**Low. Why: confirmed.**

- **Who:** A creator, or their agent, deciding whether the engine fits an idea before committing to it.
- **What:** The capability docs (`engine/agent-docs`, the mechanic playbooks, the template list) arrive only inside a scaffolded project. `bitmagic init` downloads the engine and then creates a game on the account, and there is no flag to fetch the docs without creating one. To evaluate the engine first, we called the CLI's own engine-download functions from a small script.
- **When:** 27 Nov 2026, pre-jam evaluation.
- **Where:** `bitmagic init`; the docs live in the engine tarball it downloads.
- **Why:** The docs are written for an agent already working inside a project.
- **Impact:** A throwaway game on the account, or an unsupported workaround, just to answer "can this engine do X?".
- **Suggested fix:** A `bitmagic docs` command (or `init --no-mint`) that downloads the current engine's docs and template index without creating a game.

## B2. The CLI never shows the purchased spark balance
**Low. Why: confirmed.**

- **Who:** A creator, or their agent, planning paid jobs such as forging levels and trailers.
- **What:** `bitmagic allowance` and `bitmagic usage` (including `--json`) show the 5-hour and weekly Pro allowance and whether the purchased balance may be spent, but not how many purchased sparks there are. The number (4,815 here) is only on the bitmagic.ai account page.
- **When:** 27 Nov 2026.
- **Where:** `bitmagic allowance`, `bitmagic usage`.
- **Why:** Not known.
- **Impact:** An agent cannot warn the creator that the balance is running low without them checking the website.
- **Suggested fix:** Add the balance to `allowance` and `usage`, and as a field in `allowance --json`.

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

---

## Pre-jam evaluation {#evaluation}
What the engine offers on paper, read from the engine source and docs before building anything. Each item is checked in play once the game uses it.

- **Rendering:** stock three.js (the WebGPU renderer with a WebGL fallback), with these built on top: a voxel pipeline (terrain, objects, mining, carving, debris, fluids, and a voxelizer for any model), Gaussian splats on WebGPU with colliders, coastal and open-ocean water, batched lights with a point-light pool, ink-outline, posterize and colour-grade post effects, stylized skies and foliage, and automatic quality tuning from a GPU probe and frame timing.
- **Ready-made mechanics:** shooter, first-person weapons, melee combat, platformer, driving, racing, boat racing, sailing, skiing and snowboarding, soccer, tower defense and 2D physics.
- **Systems:** NPCs with navmesh, enemy populations and animals; vehicles with AI drivers; doors and keycards; moving platforms; collectibles; weather; a HUD themed as data; start screen; saves; achievements; ghost racing; video cutscenes; runtime LLM calls; microphone voice input.
- **Multiplayer:** a lobby with auto-join, room browser and waiting room; remote characters with animation and weapon sync; combat, NPC and world sync; automatic host migration and reconnection; shared persistent state; spectators. It runs over Bitmagic's relay, which forwards messages without reading them, with one player's game acting as host.
- **Generation (sparks):** characters (plus a free ready-made library), props, models, vehicles, skyboxes, sound, music, speech, video, cover art, trailers, and whole levels from a prompt (`bitmagic forge`).
- **Testing and shipping:** `verify` boots the game in a real browser and reports what broke; `judge` grades a screenshot with a vision model; publishing goes to bitmagic.ai, Poki, Steam, iOS or GitHub Pages, and `build --single-file` makes an offline HTML file.

## What worked {#worked}
- **Setup:** `self-update` moved the CLI from 0.1.61 to 0.1.92 in one step, and `whoami --json` gave a clean signed-in and Pro check for an agent to branch on.
- **Agent docs:** about 1 MB of engine docs written for agents, with a routing playbook per mechanic, made the capability survey fast.
- **Mobile verify:** `bitmagic verify --platform mobile` emulated an iPhone 14 in portrait (390×664, DPR 3), booted on WebGPU, counted the touch controls (1 joystick, 6 buttons) and left a phone screenshot, in 2 min 20 s, with no failures and no warnings.
- **Portrait is two settings:** `"primaryPlatform": "mobile"` in `game.json` and `"mobileOrientation": "portrait"` in `world.json`; the touch joystick and buttons came for free.
- **Licence notice in every build:** the single-file build already carries "Copyright Bitmagic Oy (https://bitmagic.ai)", so an itch.io upload needs no manual notice.
- **The single-file build ran from a plain static server** in a phone viewport with no console errors: start card, Play, character, joystick, jump.

## Spark ledger {#sparks}
Every paid job, as it happens: what it made, its cost in sparks, how long it took and whether its output was kept.

| When | Command | What it made | Sparks | Time | Kept? |
|---|---|---|---|---|---|
| — | — | Nothing spent yet | 0 | — | — |

## Changelog
- **28 Nov 2026 (second edition, pre-flight):** the portrait-mobile pre-flight on a throwaway game; B3–B4 added; four items added to What worked; Slapjam 3 rules in Current state.
- **27 Nov 2026 (first edition, pre-jam):** B1–B2 from the pre-jam evaluation; the evaluation, What worked and Spark ledger sections added.
