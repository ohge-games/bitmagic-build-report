---
title: Bitmagic GDK Build Report
h1: Building a jam game with the Bitmagic GDK: what worked, what broke, what it cost
edition: Third edition (the jam build)
subject: A Slapjam 3 entry built entirely with the Bitmagic GDK, driven by Claude Code, as a test of whether Bitmagic Pro is worth keeping
updated: 30 Nov 2026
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
- **Collapse shipped for Slapjam 3 (30 Nov).** It is a one-button cinematic escape in ten levels: you press on a closing ring, and a miss plays the death and then rewinds to the last success. It was built inside the 48-hour jam with the Bitmagic GDK (CLI 0.1.92, engine 3.1355), driven by Claude Code. Every build was a `bitmagic build --single-file` (7.7–8.3 MB) pushed to itch.io with butler; `bitmagic publish` was never used. The itch page is filled and awaits the creator's publish and submit.
- **Bitmagic was used for:**
  - Generation: the skybox, a block texture, 20 comic panels, four music loops and 19 sound effects.
  - Tooling: the asset CDN, `sfx pull`, `assets add`, `check` and `verify --platform mobile` on every build.
  - Engine systems: the voxel renderer, lighting config, quality tiers, block characters, the ragdoll, particle fire and the light manager.
- **Not used, by choice:**
  - `forge`: the route needs exact geometry for the rewind timing.
  - Vehicles: scripted timing.
  - Highres characters: the ragdoll and shackles hang off the block body.
  - The engine's audio calls: no reverse.
  - Multiplayer: a one-button single-player game.
- **The multiplayer test against our own Cloudflare Durable Object did not happen**, because the jam's theme gave a single-player game. It is still the open question for keeping Pro.
- **Biggest open item:** B5. There are no published terms for generated assets, so the music, sounds, skybox and textures shipped on the creator's own call.

## Index

| ID | Severity | Title | Status |
|---|---|---|---|
| B1 | Low | The engine docs can only be read after `bitmagic init` has created a game on the account | Open |
| B2 | Low | The CLI never shows the purchased spark balance | Open |
| B3 | Medium | `bitmagic init` leaves the project without dependencies under pnpm 11 | Open |
| B4 | Medium | `build --single-file` still loads every template asset from bitmagic.ai at runtime | Confirmed in the shipped game |
| B5 | High | No published terms say who owns generated assets or whether they can be sold | Open |
| B6 | Medium | Headless test runs on Windows trap the owner's mouse in a phone-sized box | Worked around |
| B7 | Medium | On a phone, the engine's warm-up compiles only what is in view, so the first visit stalls | Worked around |
| B8 | Medium | The auto quality tuner rebuilds materials mid-run, and pinning a tier only applies on the next load | Worked around |
| B9 | Medium | Pose-layer rotations on a block character silently do nothing for the head, upper arms and hip roll | Worked around |
| B10 | Low | The engine adds its own sun and environment light, invisible from game code | Worked around |
| B11 | Low | `playCustomAnimation` silently does nothing for a clip missing from the preload list | Worked around |
| B12 | Low | Engine audio cannot play backwards or seek | Worked around |
| B13 | Low | Generated sound takes vary widely in loudness, and there is no batch of variants | Worked around |
| B14 | Low | A texture generation with a scene-style prompt comes back as a painted scene, not a tileable swatch | Worked around |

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
- **Update, 30 Nov (the jam build):** 19 sound generations at 12 sparks each (228) used up a 5-hour allowance window in about 45 minutes. The agent could see that the window was empty, but not how much of the purchased balance was left.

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
- **Update, 30 Nov (the jam build):** confirmed across ten itch builds. Every generated asset loads from the bitmagic.ai CDN at runtime: the skybox, the texture, 20 comic panels, the music and 40 uploaded or generated sounds. `Access-Control-Allow-Origin: *` made this work from itch's iframe with no changes. The entry still depends on that hosting through the rating period.

## B5. No published terms say who owns generated assets or whether they can be sold
**High. Why: confirmed.**

- **Who:** Any creator shipping generated assets off bitmagic.ai: a jam entry, a commercial game, a store page that shows them.
- **What:** bitmagic.ai has no terms page covering generated output (checked 29 Nov 2026). The home page says "Own your creations", which is marketing copy, not a licence. We could not tell whether generated music, sounds, skyboxes, textures and images are ours to use commercially, or whether they include third-party model output with its own terms.
- **When:** 28–29 Nov 2026, at each generation and again before the itch page.
- **Where:** `bitmagic generate music|sound|skybox|block-type|image`, `bitmagic cover`; bitmagic.ai.
- **Why:** Not known.
- **Impact:** Our provenance check blocks any asset whose commercial use is `unclear`. That held the four music loops out of the first audio build. They, the 19 generated sounds, the skybox, the texture and the store screenshots that show them shipped only on the creator's explicit call. For a studio, this one gap decides whether generation is usable at all.
- **Mitigation:** Shipped on the creator's call, with every generated asset flagged in our ledger so it can be pulled if the terms say no.
- **Suggested fix:** Publish output terms: who owns the output, commercial use, attribution, what happens if the subscription ends, and which underlying models each generator uses. Link them from `bitmagic generate --help` and from each `--json` result (for example a `license` or `termsUrl` field).

## B6. Headless test runs on Windows trap the owner's mouse in a phone-sized box
**Medium. Why: observed.**

- **Who:** A creator whose agent runs headless browser tests of the game on the same Windows desktop they are using.
- **What:** While a headless Playwright run of the game played, the creator's real mouse could not leave a box at the top-left of the screen. The box was about the size of the test's phone viewport (432 × 768). Each run took minutes, and the agent ran many of them.
- **When:** All through the jam. Reported on 29 Nov, when it was traced.
- **Where:** The engine's pointer-lock request on play, in headless Chromium on Windows 11. Seen in our own test driver. `bitmagic verify` launches its own browser and may do the same for the length of a verify (not isolated).
- **Why:** Headless Chromium on Windows backs pointer lock with a real hidden window at the screen origin, so the OS cursor clip lands on the owner's desktop.
- **Impact:** The owner cannot use their computer while the agent tests. It looks like a system fault, and it went unreported for a day.
- **Mitigation:** Our driver stubs `Element.prototype.requestPointerLock` in an init script before the page loads.
- **Suggested fix:** Skip pointer lock when `navigator.webdriver` is true, or under a `?nopointerlock` flag, and do the same in `verify`'s browser. A note in the testing docs would help agents that drive the game themselves.

## B7. On a phone, the engine's warm-up compiles only what is in view, so the first visit stalls
**Medium. Why: confirmed.**

- **Who:** Any game whose first moments show a small part of the level before the camera opens up. Mobile players on a first visit.
- **What:** The run waited for `onSceneWarmedUp`, yet an iPhone froze for about 9 s at the first wide shot. Later, on first visits, it dropped to 2–8 FPS each time a new stretch of the route came into view. A reload was smooth, because Safari had cached the shaders. Headless runs on a desktop GPU never showed it.
- **When:** 28 Nov 2026, the creator's phone recordings.
- **Where:** The engine's warm-up on mobile, and `engine.warmUpScene`.
- **Why:** On mobile the warm-up is light and does not uncull the scene, so it compiles only what its one view sees.
- **Impact:** The first impression on a phone is the worst one: judges play once, cold.
- **Mitigation:** After the engine's warm-up (not before: a second call before it only added a stall), we run our own tour behind the start card. The camera and the shadow-casting light visit every 10 m of the route (57 views), and every light, fire and effect is drawn once. That takes about 2 s headless and 4–5 s on a phone, and removed the stalls.
- **Suggested fix:** A warm-up option that unculls the scene, or one that takes a list of camera views or bounds. Document in `performance-best-practices.md` that the mobile warm-up covers only the view it renders.

## B8. The auto quality tuner rebuilds materials mid-run, and pinning a tier only applies on the next load
**Medium. Why: observed.**

- **Who:** A game with a fixed-timing sequence (a cinematic, a rhythm section, a race start) on a device where the frame rate dips.
- **What:** On auto, the engine dropped a tier (up to twice a session) when frames ran slow. A tier change rebuilds materials, so the stall landed at the busiest moment. `setQualityPreference` turns the tuner off, but only from the next load, so a first visit still had it on. Headless, it dropped from ultra to high during the first run.
- **When:** 28 Nov 2026.
- **Where:** The engine's quality tuner, `setQualityPreference`, `adoptDeviceQualityTier`.
- **Why:** By design as far as we can tell. The timing of a preference change is not documented.
- **Impact:** Lag at the first traps on the phone, which we first blamed on the warm-up (B7).
- **Mitigation:** `adoptDeviceQualityTier(tier, 'pinned')` at load, plus our own one-time tier climb behind the start card.
- **Suggested fix:** Let `setQualityPreference` take effect at once, or document `adoptDeviceQualityTier(…, 'pinned')` as the way to stop the tuner for this session. Add a hook (or a "not during" flag) so a game can defer tier changes until a safe moment.

## B9. Pose-layer rotations on a block character silently do nothing for the head, upper arms and hip roll
**Medium. Why: confirmed.**

- **Who:** A game that poses the player character procedurally: struggles, aiming, lying down, looking around.
- **What:** Four things in the procedural pose layer did not behave as a skeleton would:
  - The `THREE.Bone` objects under the character stay in the rest pose, so axes read from them are wrong for limbs, which sit far from rest.
  - Rotating the `head` bone moves nothing: the head part follows the torso.
  - Only the Hips pitch shows. Yaw and roll do nothing, so he could not roll onto his side.
  - The upper arms are overwritten by the animation after the pose layer runs, so he could not aim a gun.
  None of these raise an error.
- **When:** 28–29 Nov 2026.
- **Where:** The block character's animation controller and `BlockPoseSolver`. The head only offers `setHeadWorldYaw`, with no pitch.
- **Why:** The block body is posed from the controller's internal pose, not from the bones.
- **Impact:** About 3–4 hours across the four cases, each found by filming test poses.
- **Mitigation:** We rotate limbs about their own axes (measured on camera). The head part gets its own rotation after the solve. For the hip roll, the body roots turn in world space about the feet and are restored before the next solve. For aiming, the engine's `mGenAimPistol01` clip plays, with our recoil on the forearm only.
- **Suggested fix:** Document in `character-system.md` which joints the block pose layer honours, and in which frame. Better still, make the head, upper arms and full hip rotation honour it. Warn in dev when a layer writes a joint the solver ignores.

## B10. The engine adds its own sun and environment light, invisible from game code
**Low. Why: confirmed.**

- **Who:** A creator going for a dark or night look.
- **What:** Turning off our own hemisphere light, moon light and torches barely darkened the scene. The engine adds a warm directional sun (about 5.8 intensity) and lights everything from the environment map at full strength. Neither appears in game code. We found them by listing the scene's lights in the live page.
- **When:** 28 Nov 2026.
- **Where:** The engine's default lighting; `worldProfileData.lightingConfig` in `world.json`.
- **Why:** By design; the lighting config is the control.
- **Impact:** About an hour.
- **Mitigation:** `lightingConfig` with the `moonlit-street` preset, `sunIntensity` 0.12, `environmentIntensity` 0.12 and `ambientFloor` 0.03.
- **Suggested fix:** Start the lighting doc with "the engine adds a sun and an environment light; dim them in `lightingConfig`". Log in dev that they exist when a game adds its own lights.

## B11. `playCustomAnimation` silently does nothing for a clip missing from the preload list
**Low. Why: confirmed.**

- **Who:** A game playing one of the engine's library clips by name.
- **What:** `playCustomAnimation('mGenAimPistol01')` did nothing, with no warning, until the clip was added to the preload list.
- **When:** 29 Nov 2026.
- **Where:** The animation controller.
- **Why:** The clip is looked up among the loaded clips only.
- **Suggested fix:** Warn in dev (or load on demand) when the named clip is not loaded.

## B12. Engine audio cannot play backwards or seek
**Low. Why: confirmed.**

- **Who:** Any game with rewind, replay or scrubbing: the core mechanic here.
- **What:** `playSound` and `playMusic` have no reverse, rate or seek controls, so the rewind could not play its sounds backwards in step with the picture.
- **When:** 29 Nov 2026.
- **Where:** The engine's audio API.
- **Mitigation:** Our own Web Audio player on the engine's audio context. It keeps a history of every voice; on a death the tape stops and the last stretch plays reversed, then the music resumes where it was. It uses MP3s uploaded with `bitmagic assets add`.
- **Suggested fix:** Expose playback rate, start offset and a reversed buffer on the engine's sound handle.

## B13. Generated sound takes vary widely in loudness, and there is no batch of variants
**Low. Why: confirmed.**

- **Who:** A creator generating round-robin variants so a repeated sound does not repeat exactly.
- **What:** 19 `bitmagic generate sound` takes (12 sparks each) came back at very different levels. Three needed a 5–14 dB boost to match the rest and may hiss. Variants of one sound needed separate calls with reworded prompts.
- **When:** 29 Nov 2026.
- **Where:** `bitmagic generate sound`.
- **Mitigation:** Our own encoder levels every take to the same loudness before upload.
- **Suggested fix:** Normalise generated sound to a stated loudness (or add `--normalize`). Add `--variants N`, which returns N takes of one prompt as a pool.

## B14. A texture generation with a scene-style prompt comes back as a painted scene, not a tileable swatch
**Low. Why: observed.**

- **Who:** A creator, or their agent, who leads every prompt with the game's style line.
- **What:** With our style line first ("an ancient sky temple … above a sea of moonlit clouds…"), a "seamless texture" came back as a picture of a temple with a sky. The second try led with the format and dropped the style line, and was kept.
- **When:** 28 Nov 2026.
- **Where:** `bitmagic generate block-type`.
- **Why:** The model followed the scene description over the texture words that came after it.
- **Cost:** One wasted generation.
- **Suggested fix:** Have `block-type` add its own tileable, top-down framing ahead of the user's prompt, and say in its help that scene words in the prompt win.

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
- **Agent docs during the build:** the `engine-api/` digest answered most "does this exist" questions in one grep. `check` was fast enough to run after every edit.
- **Comic panels:** 20 `generate image` panels at 3 sparks each. 19 were kept on the first take, and the characters stayed on-model across pages (one rejected for drawing the hero twice).
- **The painted skybox and the carved-stone texture** turned the look round in one pass. The creator saw almost no difference between graphics tiers until they went in.
- **Lighting as data:** once found (B10), `lightingConfig` gave a convincing night in four numbers.
- **The library and uploads:** `sfx pull` brought in 42 library sounds with their provenance rows written, and `assets add` put our own MP3s on the CDN with CORS that works from itch.
- **`verify --platform mobile` on every build** never gave a false failure and caught nothing we had not already seen. It is a cheap gate.
- **The engine ragdoll and particle fire** worked as documented inside a scripted, rewindable game.
- **The Stop hook running `bitmagic reload`** kept the creator's dev tab current with no effort from the agent.
- **`--single-file` builds of 7.7–8.3 MB** ran on itch's iframe on desktop and iPhone across ten builds.

## Spark ledger {#sparks}
Every paid job: what it made, its cost in sparks, how long it took and whether its output was kept. The creator's account shows **365 sparks for the whole game**. The rows we recorded add up to 288, so the four music loops, the cover, the skybox and the two textures came to 77 between them.

| When | Command | What it made | Sparks | Time | Kept? |
|---|---|---|---|---|---|
| 28 Nov | `cover` | Start-screen cover (later replaced on itch by gameplay frames) | in the 77 below | — | Yes (in game) |
| 28 Nov | `generate skybox` | Night sky over a cloud sea | in the 77 below | — | Yes |
| 28 Nov | `generate block-type` × 2 | Carved-stone texture (first take painted a scene, B14) | in the 77 below | — | 1 of 2 |
| 29 Nov | `generate image` × 20 | Comic panels between levels | 60 | — | 19 of 20 |
| 29 Nov | `generate music` × 4 | 60 s loops: temple, chase, Vance, ending | in the 77 below | — | Yes |
| 29 Nov | `generate sound` × 19 | Tug strains, impacts, crumbles, splats, metal, the hero's engine | 228 | ~45 min | Yes (listen pass pending) |
| 28–29 Nov | cover, skybox, textures and music together | Not broken out per job | 77 | — | — |
| **Total** | | | **365** | | |

## Working with Bitmagic from Claude Code {#claude-code}
Recommendations from the agent's side, beyond the cards above. The CLI and docs are written for agents, and it showed: most of the jam ran without the creator touching a terminal. These would close the rest of the gap.

- **`--original-prompt` on every command is easy to drop.** A project setting or environment variable (for example `BITMAGIC_ORIGINAL_PROMPT`), or picking it up from the session, would count prompts without relying on the agent remembering every call.
- **Testing must not take over the owner's desktop** (B6). Agents run browsers many times an hour.
- **Put the cost and the licence in every `--json` result:** sparks charged, the balance left (B2) and a terms link (B5). That way the agent can log spend and provenance without estimating.
- **A non-interactive path for every fix the CLI suggests** (B3). An agent cannot answer `pnpm approve-builds`.
- **Silent no-ops are the most expensive bugs for an agent** (B9, B11). It cannot see the screen, so a call that does nothing costs a filmed probe each time. Dev-mode warnings for an ignored pose joint, an unloaded clip or a quality change mid-run would each have saved an hour.
- **An itch.io target.** `publish` covers bitmagic.ai, Poki, Steam, iOS and GitHub Pages; jams live on itch. `bitmagic publish --target itch` wrapping butler, with the asset bundling from B4, would make a jam entry one command.
- **Say what the warm-up covers** (B7) in the mobile docs. That was the one problem the headless tests could not see.

## Changelog
- **30 Nov 2026:** spark ledger total, 365 from the creator's account.
- **30 Nov 2026 (third edition, the jam build):** Collapse shipped. Added B5–B14, a section on working from Claude Code, the jam's wins and the spark ledger. Updated B2 and B4. Replaced Current state.
- **28 Nov 2026 (second edition, pre-flight):** the portrait-mobile pre-flight on a throwaway game; B3–B4 added; four items added to What worked; Slapjam 3 rules in Current state.
- **27 Nov 2026 (first edition, pre-jam):** B1–B2 from the pre-jam evaluation; the evaluation, What worked and Spark ledger sections added.
