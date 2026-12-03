# Mod Package Spec (tracks, racers, pilots, planets, variants, packs, languages, campaigns)

**Status:** design, agreed 2026-11-27 to 2026-12-03. Planning only; nothing reads this yet.
**Rule:** pick the design that is simpler and still covers everything. Add a mechanism only for a
real, named gap.
**Relation to other docs:**
- Uses the `mod.json` shape from `MODDING_API_ROADMAP.md` (Hosting and distribution) with
  eight new `kind`s.
- For content packages it replaces `depends` / `depends_on`, library packs and cross-package
  references from `MODDING_ARCHITECTURE.md` §4: files shared by hash cover all of those. The one
  dependency left is on **code** (`requires_code`, §3): data can only use behaviour the game or a
  plugin provides.
- `MODDING_ARCHITECTURE.md` lets a pack override fields of a stock entity by slug. This spec
  doesn't: a race change to stock content is a remix (new slug), a look change is a variant.
- Stock IDs (`vanilla:track:NN`, `vanilla:planet:N`) come from `TRACK_PR_RESTACK_PLAN.md` and the
  live times boards (§3).
- The race-settings descriptor is the one locked in the game-modes design (Modes + Modifiers,
  2026-07-04): §3.
- Track field names are the frozen schema in `TRACK_PR_RESTACK_PLAN.md` §4.1 (what PR #316
  parses).
- The pod design in `POD_MODDING_ROADMAP.md` (sockets, parts, drivers) is what goes inside a
  racer package.

---

## 1. The whole idea

- A package is a folder of plain files, split by scope, plus a `mod.json` that maps each file
  name to its sha256.
- Every file is stored once, by hash, in `assets/content/<first 2 hex>/<sha256>`.
- The loader resolves a name through the manifest. **A file that exists in the package folder
  wins; otherwise the manifest hash points into the store.** So people can make a package by
  hand (just put files in a folder), and an installed download needs only its `mod.json`.
- Upload: the tool hashes every file and the server stores only hashes it doesn't have yet.
  Download: the game hashes what it has and fetches only the hashes it's missing.
- Every track and racer is **race files** (hashed; they key records and multiplayer) plus **look
  files** (free to swap).
- A **pilot** is a look-only package (names, voice, puppet, portrait) that can sit in any pod.
- A **campaign** is circuits of track slugs with unlock rules, payouts, rewards and race
  settings (§7).
- A **variant** is a small package that targets a track or racer and replaces some of its look
  files.
- A **planet** is a look-only preset (name, holo, icon, default sky, fog, music) that tracks name.
- A **pack** replaces stock look assets by name (sprites, fonts, UI layout, sounds, cutscenes).
- A **language** adds or replaces text, voice and cutscenes for one language.

The store covers shared textures and sounds, updates (a new manifest; only changed files
download), and reuse of stock assets. Variants cover weather options, HD model and texture
upgrades, pod skins and pod transmog.

**Two rules keep look files out of the race:**
- **Race code reads only race files.** Where retail race code reads presentation data, that data
  either moves into a race file (cameras, §2) or the race code reads the race-file equivalent
  (engine positions from the `ground_probe`, §2).
- **Presentation code never draws the physics RNG.** The fixed-timestep split (#337) already
  gives code outside the physics tick its own cosmetic stream. Known offenders called from inside
  the tick move to the cosmetic stream explicitly:
  - voice lines (`swrSound_PlayRandomSfx` draws only if a matching voice file exists, so a
    different voice set would change the race);
  - the exhaust plume (`swrRace_UpdateEngineExhaust`, plus an extra draw for the `steady` plume
    style).
- **Three random streams:** the game stream (physics, AI, `core.*` trigger actions, in retail
  order), the cosmetic stream (presentation), and a mod stream for non-`core` actions, seeded from
  the race start state, so mod randomness is deterministic and synced but never shifts the game
  stream (the refined core dossier's third stream).

## 2. Kinds and files

```
<game>/assets/tracks/<slug>/     mod.json  track.json  collision.gltf  spline.json  look.json  model.gltf  model.bin  textures/*.png  music.wav  sounds/*.wav  preview.png  [validation.rep]
<game>/assets/racers/<slug>/     mod.json  racer.json  look.json  model.gltf  model.bin  [model_lod.gltf]  textures/*.png  animations.json  sounds/  portrait.png  preview.png
<game>/assets/pilots/<slug>/     mod.json  pilot.json  puppet.gltf  puppet.bin  [textures/*.png]  [sounds/]  portrait.png  [flag.png]
<game>/assets/planets/<slug>/    mod.json  planet.json  [holo.gltf]  [icon.png]  [textures/]  [sounds/]
<game>/assets/variants/<slug>/   mod.json  variant.json  <any look files of the target>
<game>/assets/packs/<slug>/      mod.json  pack.json  <replacement files>
<game>/assets/languages/<slug>/  mod.json  language.json  strings.json  [voice/]  [cutscenes/]
<game>/assets/campaigns/<slug>/  mod.json  campaign.json  [sounds/]  [preview.png]
```

- `assets/tracks/<slug>/track.json` is where shipping code already loads custom tracks (#316), so
  every kind follows it. The hash store is `assets/content/`.
- There's also a per-user fallback in `%LOCALAPPDATA%\SW_RACER_RE\` for a game folder that isn't
  writable.
- **Audio:** sounds and music are WAV today (custom sounds register as WAV, RIFF-checked). Ogg is
  accepted once the OpenAL audio build (`AUDIO_REPLACEMENT`) is the default. Any sound field can
  name a stock sound by its `Sounds.map` name instead of a file (`{"stock": "<name>"}`).

### Track

| File | Contains | Race |
|---|---|---|
| `track.json` | `inherit` (stock base, a `vanilla:track:NN` id or alias), `planet_track_number`, `favorite_pilot` (see below), `rules` (`point_to_point`, `laps_default`, `mirror_allowed`), custom `surfaces` (see Surfaces), AI (level, spread, branch windows, `boost_hint`), trigger region grid layout (0/1/2), ambient cues that draw the game RNG (Baroonda's `random_call`), plus the other sim fields reserved in the frozen schema | yes |
| `collision.gltf` + `.bin` | Collision meshes (`collidable`, surface names, strict-spline, not-racing zone), trigger nodes (id, type, settings, target node, `always_active`), load triggers | yes |
| `spline.json` | The racing line: control points and branch links (AI, lap progress) | yes |
| `look.json` | `planet` (a planet slug, soft; see Planet), listing (`circuit`, `order`: where free play shows the track), the frozen schema's `environment` presentation fields: planet name, holo (tilt, spin, model, moon count, icon), fog, suns (a list), skybox, weather by lap, colours, music, intro sting, ambient cues with lap-progress ranges, pre-race cutscene, fly-by (camera spline, start node), minimap (density, hidden spline-node ranges), holo map (model, scale, offset), splitscreen wide FOV, surface looks (kick-up effect and dust colour, rumble, reflections, weather; see Surfaces), trigger FX assets, light-streak cull distance, reverb preset, colour grade, `medals` (goal times, see below) | no |
| `model.gltf` + `.bin` | Everything you see. Fog and lighting zones, light streaks, materials (scroll, flip, blend, flipbook) | no |
| `textures/*.png`, `music.wav`, `sounds/*.wav`, `preview.png` | Assets referenced from the above | no |
| `validation.rep` | The author's validation run (see below) | no |

- **`favorite_pilot`** (the frozen schema's name) sets the pace-setter AI and roster slot 1, and
  winning there unlocks that racer. It takes a racer slug, or a stock pilot id number as #316
  writes it today. It's a soft reference: if that racer isn't installed, the field is ignored, so
  packages still don't depend on each other. It's part of `track.json`, so changing it starts new
  records.
- **`rules.point_to_point`**: the track has a start and a finish, not laps. Set at conversion,
  checked against the spline by the validator, known before download. Medals then use `total`
  only, and laps settings don't apply.
- **Ambient cues** are look, except one that draws the game RNG (Baroonda's `random_call`): that
  draw changes the race, so it sits in `track.json`.
- **Validation run** (from Trackmania, where a map can't be published until its author has
  finished it): `validation.rep` is a replay of the author finishing the track at its medal
  `laps`, with no modifiers.
  - It records what it was driven on: track slug + content hash, racer slug + hash, upgrades,
    seed, then the inputs per physics tick. It isn't hashed itself (it names the hash it
    validates), so it sits with the look files.
  - It proves the track can be finished and sets the **author time** (total and best lap): a
    fourth medal tier above gold.
  - It's a replay in the common replay format (§3, Replays), so it carries the build class it
    was driven on. Fixed-timestep physics replays exactly on the same build class (x86 with
    retail FP; x64 and x87 differences across CPUs are the replay roadmap's main open risk), so
    the game or junkyard re-runs it on the x86 oracle build to check the finish and the time. A
    replay that doesn't finish, or names another hash, doesn't validate.
  - Changing a race file changes the hash, so the author drives a new validation run, as in
    Trackmania. Look-only edits keep it.
  - Without one the track still plays locally and is marked "not validated"; junkyard requires
    one (§8). Stock tracks need none.
- **`medals`** are the track's goal times:
  `{"laps": 3, "total": ["2:05.000", "2:12.000", "2:25.000"], "lap": ["0:40.100", "0:42.500", "0:46.000"]}`
  (gold, silver, bronze; `m:ss.mmm`; either list optional).
  - Default: derived from the author time with Trackmania's rule, gold x1.06, silver x1.2,
    bronze x1.5, each rounded up to the next whole second. The author can set any of them by
    hand instead.
  - `total` is race time at `laps` laps (default 3); `lap` is best lap and holds at any lap count.
  - They hold in a full field or a solo time trial, mirrored or not, with no modifiers.
  - Shown in free play, time trial and campaigns. The best medal earned is saved with the
    track's records, keyed on (slug, hash) like them.
  - They're in `look.json`, not `track.json`, on purpose: they're goals, not race data, so
    retuning a medal never changes the track hash or splits its leaderboard. An author who
    changes the geometry bumps the hash anyway and retunes the medals in the same version.
  - Stock tracks have none until someone authors them; the stock dump can ship a community
    `medals` set as stock look data.
- **AI branch windows** replace retail's fixed script ids 1..6 (`swrRace_AutopilotSteer`,
  `swrRace_UpdatePlayerControl`): a list of lap-fraction ranges, each with the spline branch to
  force, and whether it also applies to the player (retail scripts 5 and 6 do).
- **Not-racing zone and `always_active`** replace two planet-keyed rules: the Ando Prime box in
  `swrObjJdge_IsRacerRacing`, and the Ando Prime `BreakDestructable_202` trigger tested every
  frame for every pod.
- The **spline variant** only hides control-point ranges on the minimap (its one caller), so it
  is a look field, stored as node ranges.
- A trigger that moves visible parts (doors, animations) targets a node in `model.gltf` by name.
  A replacement model must keep those names; the validator checks it.
- **Legacy layout:** a single #316 `track.json` (Mute City) stays readable. Its `environment`
  block is read as the look and its `ai` block as race data. Field names are the same in both
  layouts; they only move between files.
- **Trigger ids** are stable and unique within a track (the validator checks it): multiplayer
  syncs "trigger N fired", and a reused id desyncs (bug B8).
- **Old junkyard tracks** (#316 RAWM/RAWS/RAWT, and old whole-block packs) have one model file for
  both collision and look, and textures by `block_index`. A converter splits them where the
  collision flags allow; anything it can't split becomes a "legacy" package whose every file is
  a race file, keeping its old hash (§3).

### Surfaces

A surface is what a collision mesh does to a pod. It uses the same vocabulary as triggers (the
swrObjTrig action lists) and the modifier shape, in two forms: **modifiers** that hold while the
pod is on the surface, and **actions** that run when it gets on or off. Retail already joins the
two: a mesh's surface block carries that mesh's trigger list.

What retail's tags do (`swrRace_UpdateSurfaceTag`, standalone src, read 2026-12-03):

| Form | Tags | Effect |
|---|---|---|
| While on (physics) | `Fast` | speed bonus eases toward 200 (rate 25) |
| | `Slow` | traction 0.75 (eased, rate 0.5); cancels boost in zero-g |
| | `Swst` | traction 0.1; always cancels boost |
| | `Slip` | grip 0.2 (eased, rate 0.5) |
| | magnet (`unk1` 0x20) | gravity along the surface normal |
| | `Lava` | burning engines aren't put out |
| On enter | `ZOn` / `ZOff` | enter / leave zero-g |
| | `Fall` | respawn once grounded |
| | the mesh's triggers | fire (the trigger system) |
| Rules and AI | `NRSp` (also `Lava`, `Fall`) | not a valid respawn point |
| | `Side` | AI tilts |
| | `Flat` | AI reuses its ground raycast (speed only) |
| Look | `Dust`, `Snow`, `Wet`, `Ruff`, `Soft`, `Swmp` | which kick-up effect plays; `Swmp` also plays the swamp rumble |
| | `Mirr` | pod reflection |
| | `NSnw` | weather off |

A surface definition:

```json
"surfaces": {
  "lightningpirate.ion-strip": {
    "while":   [{"stat": "speedBonus", "op": "set", "value": 260, "ease": 25},
                {"stat": "grip", "op": "set", "value": 0.6, "ease": 0.5}],
    "enter":   [{"do": "core.sound", "asset": "sounds/zap.wav"}],
    "exit":    [],
    "respawn": true,
    "ai":      {"tilt": false}
  }
}
```

- **Built-ins:** every retail tag is a built-in surface (`core.fast`, `core.slip`, `core.zon`,
  `core.nrsp`, ...), as retail trigger types become built-in action lists. Stock tracks use only
  built-ins, so their physics stays exactly retail (lockstep).
- **Custom surfaces** live in `track.json` `surfaces` (race data, hashed). Their `look` half
  (kick-up effect, dust colour, rumble, reflections, weather) goes in `look.json` under the same
  name, next to the built-ins' looks, so a variant can restyle a surface without touching the race.
- A collision mesh lists surface names (`extras.swr.surface`). **Stacking:** they apply in list
  order and a later `set` wins, which is retail's own rule (`Swst` overrides `Slow`); the stock
  dump writes tags in retail's order.
- **Determinism:** `while` modifiers run every physics tick and may not use randomness;
  randomness belongs in actions, which draw in list order. A track with custom surfaces is
  "modded, not retail-comparable", like one with mod actions.
- **One vocabulary across the game:** upgrades (always), campaign and game-mode settings (a whole
  race), surfaces (while on them) and trigger actions (once) all use the same stats, modifier
  shape and action registry. An "all ice" game mode adds `core.slip` to every surface.
- `while` targets need stats that don't exist as named fields yet (`speedBonus`, `traction`,
  `grip` for `surfaceSpeedBonus` / `surfaceSpeedFactor` / `surfaceGripFactor`); the stat names
  are fixed with the refinement of `swrRace`.


### Racer

| File | Contains | Race |
|---|---|---|
| `racer.json` | Handling stats (the `PodHandlingData` row, `hoverHeight` included), optional `upgrades` (see below), optional `ground_probe` (see below), cameras (chase trail and height, first-person offsets), `flame_attack` | yes |
| `look.json` | Pod name, description, default pilot (pilot slug), exhaust plume style, engine sound. Optional overrides for anything derived (see Defaults) | no |
| `model.gltf` + `.bin` | Parts as named nodes: `cockpit`, `engine_*` (any number), and optional `cable_*`, `binder_*`, `exhaust_*`, `damage_*`, `glow_*`, `trail_*`, `spin_*`, `pilot`, `hand_l` / `hand_r`. **Node origins are the sockets** | no |
| `model_lod.gltf` (optional) | Low-detail model for distant and AI pods; generated if missing | no |
| `animations.json` | Part drives (§5) | no |
| `textures/*.png`, `sounds/`, `preview.png` | Assets | no |

- **Cameras are race data.** The camera position feeds `lodDistance`, which gates full physics
  for other pods, voice lines and some AI checks. So transmog keeps A's cameras.
- **Reference camera rule:** race code computes `lodDistance` from the authored camera (in
  `racer.json`) for the view mode the player picked, as retail does. Player camera overrides
  (height, trail, FOV, cockpit offset), the free camera and director cams are presentation and
  never feed it. Race TV already clamps AI `lodDistance` this way. A later refined fix can make
  the gates fully camera-independent and move cameras to the look.
- **Pre-race sweep is computed**, not authored: the keyframes come from the `cockpit` and
  `engine_*` socket positions and the model bounds. Retail adds two per-pod tweaks
  (`sweepCockpitOffset` / `sweepEngineOffset`), which the stock dump writes as look overrides.
  To verify with lockstep: the sweep camera sets `lodDistance` during the countdown; if that
  reaches the parked pods' physics, the fix is a fixed `lodDistance` before the start.
- **`flame_attack`** = Sebulba: the human taunt button fires it; AI fires it from lap 3 when
  someone is close ahead. Its probe uses the `ground_probe` engine points, never the model.
- **Fused engines (Neva Kee) are look, inferred from the model:** engines with no `cable_*` /
  `binder_*` nodes between them and the cockpit, or no `engine_*` nodes at all. Every retail
  `SWR_PILOT_NEVA_KEE` case is presentation: engines snapped to the cockpit, tether skipped, no
  binder ignition, cables hidden, smoke offset, scrape-spark footprint, first-person height.
- **Plume** = how the exhaust flame is drawn (`updateExhaustPlume`): `spin` (default: flicker
  plus spin with race time), `steady` (fixed size, random alpha, no spin; retail Aldar Beedo,
  Ark "Bumpy" Roose, Ben Quadrinaros) or `still` (flicker, no spin; retail Mars Guo, Dud Bolt).
- **AI pods** use the shared AI handling profile (`swrRacer_AI_PodHandlingData`) plus only
  `hoverHeight`, `bumpMass` and `intersectRadius` from their own row.
- **No pod-on-pod collision box.** Contact (`ResolvePodCollision`) uses a fixed radius plus
  `bumpMass`. The slot-62 mesh box only places scrape sparks.
- **Engine sound:** retail has no per-pod sample. Pitch comes from base `bumpMass` and the AI loop
  from pilot id parity; the stock dump writes that as the default.

**Model nodes** (names in the style of Racer Revenge's `nullcg` / `binder*` / `*SPIN*` /
`damage00` conventions; every one optional except `cockpit`, each with a fallback):

| Node | Used for | If missing |
|---|---|---|
| `cockpit`, `engine_*` | Part sockets (drawing, sweep, shadows) | `engine_*` missing = fused engines |
| `cable_*` | Cable ends between cockpit and an engine | Closest points between cockpit and engine |
| `binder_*` | Energy binder ends between engine pairs | Inner faces of each engine pair's bounding boxes |
| `exhaust_*` | Exhaust plume and glow anchor | Back face of each engine's bounding box |
| `damage_*` | Where engine smoke and fire spawn | Retail's offset from the engine origin |
| `glow_*` / `trail_*` / `spin_*` | Part behaviour: faces camera / stretches with speed / spins with throttle | Rigid |
| `pilot` | Seat for the pilot puppet | Cockpit origin |
| `hand_l` / `hand_r` | Where the puppet's hands grip the controls | Puppet's own pose |

**Upgrades: optional per-pod curves.**
- Retail applies one global table to every pod (`swrRace_ApplyUpgradesToStats` /
  `swrRace_CalculateUpgradedStat`): 7 categories, levels 0 to 5, each part's health (0..1)
  scaling its step, then a clamp. Two shapes:
  - **add:** `stat + health * step[level]`;
  - **scale:** `stat * (1 - health * step[level])`, for the stats where lower is better.
- `racer.json` may carry an `upgrades` block that replaces any category's steps (and clamp) for
  this pod. A missing category uses retail's table, so stock pods and pods without the block
  race exactly as retail. The default path keeps retail's float expression so lockstep holds.
- It's a race field (in the content hash). Watto's shop, prices and the garage stat bars are
  unchanged; only what a part does on this pod changes.

```json
"upgrades": {
  "traction":     {"stat": "antiSkid",     "op": "add",   "steps": [0.05, 0.10, 0.15, 0.20, 0.25], "clamp": [0.01, 1.0]},
  "turning":      {"stat": "turnResponse", "op": "add",   "steps": [116, 232, 348, 464, 578],       "clamp": [50, 1000]},
  "acceleration": {"stat": "acceleration", "op": "scale", "steps": [0.14, 0.28, 0.42, 0.56, 0.70],  "clamp": [0.1, 5.0]},
  "top_speed":    {"stat": "maxSpeed",     "op": "add",   "steps": [40, 80, 120, 160, 200],         "clamp": [450, 650]},
  "air_brake":    {"stat": "airBrakeInv",  "op": "scale", "steps": [0.08, 0.17, 0.26, 0.35, 0.44],  "clamp": [1, 1000]},
  "cooling":      {"stat": "coolRate",     "op": "add",   "steps": [1.6, 3.2, 4.8, 6.4, 8.0],       "clamp": [1, 20]},
  "repair":       {"stat": "repairRate",   "op": "add",   "steps": [0.10, 0.20, 0.30, 0.40, 0.45],  "clamp": [0, 1]}
}
```
(Retail values, read from the standalone src. `stat` and `op` are fixed per category in v1; a
pod changes `steps` and `clamp`. Letting a category drive a different stat is a later idea.)

**Modifiers: one shape for every stat change.** An upgrade entry is an instance of a general
modifier, the same idea as Galactic Racer's tune sets (`stat path, operation, value`), which
serve its upgrades, traits, status effects and difficulty alike:

```json
{"stat": "maxSpeed", "op": "add", "value": 40, "clamp": [450, 650]}
```
- `stat` = a handling field name (the `PodHandlingData` names); `op` = `add`, `scale`
  (`stat * (1 - value)`, retail's form), `mul` or `set`; `clamp` optional.
- An upgrade category is a modifier with one value per level (`steps`), multiplied by part
  health.
- Later users of the same shape, with no new format: difficulty and handicaps (player and AI
  modifier lists), game-mode Rules, status effects. Anything that changes a stat this way is
  race data and goes in a race file.
- Stock paths keep retail's exact float expressions; the generic path only runs for custom data.

**Engine positions: sockets vs ground probe.**
- Retail uses one pair of offsets (`swrRacer_PodVisualData` `hoverPadOffsetA` = cockpit,
  `hoverPadOffsetB` = engine, mirrored in X) for both drawing and one physics measurement.
- **Drawing:** where the engines and cockpit sit, the four ground shadows, the cockpit tether,
  cables, exhaust and glow. In the spec these are the named node origins in `model.gltf` (look):
  set them in a 3D program, tweak freely, and skins and transmog can move them.
- **Physics:** `swrRace_UpdateHoverPads` projects the two engine points onto the ground; the
  lower one minus 2 becomes the pod's ground distance (`groundToPodMeasure`). That drives the
  15-unit grounded test (terrain drag, surface speed), the lean from turning, the ZOFF < 12
  check and the AI dive check. The cockpit point plays no part. `hoverHeight` in the handling
  row stays the real ride-height setting; this is a small side effect at the margins (pitch,
  crests), but it would let a look change alter a race.
- So `racer.json` gets an optional **`ground_probe`** `{"engine": [x, y, z]}` that only the
  ground-distance code (and the flame probe) reads. The stock dump writes each stock pod's
  retail engine offset there (engine Z is non-zero on 7 pods: Anakin -0.44, Aldar Beedo -0.60,
  Ark "Bumpy" Roose -0.98, Mars Guo +0.40, Ben Quadrinaros -2.22, Toy Dampner and Bullseye
  Navior +0.08), so stock races stay exact. A custom pod without one gets a fixed standard
  probe: a constant, never read from the model. Authors never need to touch it.
- With transmog, B's engines are drawn at B's sockets while A's probe does the physics.

### Pilot

- A pilot is look only: `pilot.json` (pilot name, voice set, taunt text), `puppet.gltf` (the
  hangar and cockpit puppet with its animations), `portrait.png` and an optional `flag.png`.
  - Retail draws portraits at three sizes (select screen, standings, HUD); the game makes all
    three from `portrait.png`, and `portrait_small.png` / `portrait_tiny.png` override them.
  - `flag.png` is the pilot's flag icon in the race HUD list (`PodData` +0x2c); missing = a
    plain flag in the racer's livery colour.
- The voice set is plain lists of sound files per category, like Revenge's
  `speech\podNN\*.ini`; the game picks one at random (cosmetic stream). An empty or missing
  category stays silent.

```json
{
  "schema": 1,
  "name": "Kaz Vettrel",
  "voice": {
    "race":      ["sounds/go.wav", "sounds/yeah.wav"],
    "hit":       ["sounds/ow.wav"],
    "win":       ["sounds/win.wav"],
    "taunt":     ["sounds/taunt.wav"],
    "announcer": ["sounds/ann_name.wav"],
    "hangar":    ["sounds/hangar1.wav", "sounds/hangar2.wav"]
  },
  "taunt_text": "See you at the finish!"
}
```
(Category names follow retail's voice slots; the exact list is fixed when the stock dump is
written.)
- A racer's `look.json` names its default pilot by slug. The player can put any installed pilot
  in any pod; the profile stores the choice per racer slug.
- It's a separate choice from the variant (one active variant per pod would otherwise make a skin
  block a pilot swap), so a pod has two cosmetic slots: variant and pilot.
- The pod model's `pilot` node is the seat; the puppet's scale is derived from the cockpit size.
- Records and multiplayer ignore it. Voice draws go through the cosmetic RNG stream (§1), so a
  different voice set can't change the race.
- Retail ties a few look values to the pilot id (AI engine loop from id parity, plume style). In
  the spec those are racer look fields, so swapping pilots doesn't change them.

### Variant

- `variant.json`: `target` (a track or racer slug) and a display label.
- The variant contains any subset of the target's look files. Anything it doesn't ship falls back
  to the target's file.
- **One active variant per track or racer.** The player picks it per slug and the profile stores
  the choice. Stacking (combining several) is deferred until there's a real need.
- Typical variants:
  - weather = a new `look.json`;
  - HD upgrade = a new `model.gltf` plus textures;
  - pod skin = any of a racer's look files.
- A pilot swap isn't a variant; it's its own slot (see Pilot).
- **Transmog:** a pod can use another racer's look files as its variant: stats and cameras from
  A, look from B. Its variant list shows A's own variants plus every other racer. Standings can
  show "A (as B)". Splitscreen's "same pod" light tint compares the race identity (A).
- Variants never touch race files. Records ignore them. In multiplayer they're cosmetic and each
  player picks their own; a player who lacks one sees the target's default look.

### Planet

- A planet is look only: `planet.json` with `name`, holo (`holo.gltf` or the generated sphere,
  tilt, spin, moon count), `icon.png`, and default look values for its tracks (sky, fog, colours,
  music, ambience, reverb). It's the "planets as presets" idea from the refinement roadmap and the
  `planet.json` from the custom-tracks roadmap.
- A track's `look.json` names it (`"planet": "lightningpirate.hoth"`). Its own fields win over
  the planet's; a missing planet falls back to the track's fields, so it's a soft reference, not
  a dependency.
- The planet select screen groups tracks by planet slug, with no 8-planet limit (the track
  registry lifts it). The stock dump writes the 8 retail planets as `vanilla:planet:0..7`.
- Planet name markup (retail's `~f4~c~s` prefix) is added by the game, never written by authors.

### Pack

- A pack replaces stock look assets by their stock names: sprites (sprite manifest names, HD or
  SVG), fonts (TTF), UI layout overrides (keyed by EXE call site), sounds (`Sounds.map` names) and
  cutscene videos.
- `pack.json` maps each stock name to a file in the pack. Several packs can be active; the player
  orders them and a later pack wins per name.
- Look only: never in records or multiplayer.

### Language

- `language.json` names the language (`"code": "pt-BR"`, display name); `strings.json` maps text
  keys to text; `voice/` and `cutscenes/` overlay stock voice lines and cutscenes by name, as the
  EFIGS overlays do.
- Stock text is keys (`SCREENTEXT_497`), so the stock dump writes keys, not English: display text
  can be `{"key": "SCREENTEXT_497"}` as well as a string or language map (§3).
- Files are UTF-8; the game maps them to its font's character set (open question 14).

### Livery

Taken from Galactic Racer, where a livery is three independent picks (palette, pattern, patina)
shared across vehicles. Colourways then need no texture editing.

- **Pattern** = a mask texture in the model. A material opts in with
  `extras.swr.livery: {"mask": "textures/hull_mask.png", "uv": 1}`. Mask channels R, G and B
  tint with palette colours 1, 2 and 3 over the base texture; where the mask is empty the base
  texture shows. A variant can ship a different mask (a new pattern) like any look file.
- **Palette** = three colours. A shared `palettes` list ships with the stock content; the player
  can also pick custom colours.
- **Finish** = `paint`, `metal`, `rust` or `gold`: a roughness / metal preset over the tinted
  areas.
- A racer's `look.json` sets the default (`"livery": {"palette": ["#c8b9a0", "#a03824",
  "#595959"], "finish": "paint"}`). The player's pick is stored per racer slug, a third cosmetic
  slot next to variant and pilot.
- **Multiplayer:** a livery is three colours and a word, so it travels in the session handshake
  and everyone sees each player's colours, even without any extra files. (Variants and pilots
  still fall back to the default look for a player who lacks them.)
- Stock pods have no masks, so a livery changes nothing until a model (an HD variant, say)
  ships one. Needs the mask blend in our renderer.

### Heat glow

Galactic Racer's vehicle materials stack a heat layer (`ML_Heat`): a mask (a texture channel or
vertex colour, `Heat Mask Channel`) says which metal can glow, game heat values (idle, boost,
overheat: `MF_GetIdleHeat` / `MF_GetAfterburnerHeat` / `MF_GetRamjetHeat`) drive it, and a
colour curve (`HeatCurves`) maps heat to a dull red through orange to white-hot emissive. A
separate bluing layer adds the blue-purple tint of heat-tempered metal.

Our game already has the value: `engineTemp` (100 = cool; boosting drains it at `heatRate`, it
recovers at `coolRate`; under 50 it's hot, under 20 the engine catches fire). The look only reads
it, so it's pure presentation.

- A material opts in with `extras.swr.heat`:
  ```json
  {"mask": "textures/engine_heat.png", "channel": "R",
   "signal": "heat",
   "curve": [[0.0, "#000000"], [0.5, "#5a0a00"], [0.8, "#ff4a10"], [1.0, "#ffd890"]],
   "intensity": 2.0}
  ```
  - `mask` + `channel`: where it glows (exhaust cones, nozzle rings, intake lips); `"vertex"`
    uses vertex colour instead of a texture.
  - `signal`: a named game value, the same list `animations.json` uses (§5). `heat` =
    `(100 - engineTemp) / 100` for that engine, so a damaged or burning engine glows on its own;
    `boost` and `throttle` work too.
  - `curve`: heat to emissive colour; `intensity` scales it (feeds bloom once the HDR pass
    lands).
  - The glow fades in and out over a short time (thermal lag) so a single boost tap doesn't
    flash it.
- **Derived default:** with no mask, a material can still glow near each `exhaust_*` node, fading
  with distance from it. For stock pods this is a player option (off = vanilla look).
- Later: a permanent bluing tint that builds up with time spent hot, like Galactic Racer's
  bluing layer.

**Whole-file rule:** any change to a race file starts new records; look files never do.

### Defaults: derive what can be derived

Authors set creative choices (names, music, weather, fog on or off, voice set, cutscene). Most
other look values come from the model or from standard glTF features.

- **Look values:** if a field is missing, the game computes it at load. A field that is present
  overrides the computed value.
- **Race values:** never inferred at load, because a look change would then change the race. An
  authoring tool may suggest them and write them into the race file.
- **Stock dump:** always writes explicit values, so stock content stays exactly retail.
  Inference only fills gaps in custom content.

| Kind | Field | Derived from |
|---|---|---|
| racer | Engine and cockpit sockets | Origins of `engine_*` and `cockpit` nodes |
| racer | Fused engines | `engine_*` nodes with no `cable_*` / binder sockets to the cockpit, or no `engine_*` nodes |
| racer | Pre-race sweep keyframes | `cockpit` / `engine_*` sockets and model bounds |
| racer | Plume style | `spin` |
| racer | Exhaust anchor and glow size | `exhaust_*` nodes, else the back face and size of each engine's bounding box |
| racer | Cable anchors | `cable_*` empties, else the closest points between cockpit and each engine |
| racer | Part behaviours | Node-name prefix: `glow_` (faces camera), `trail_` (stretches with speed), `spin_` (spins with throttle), `cable_` / `binder_` (stretched between sockets); everything else rigid |
| racer | Upgrade curves | Retail's global table |
| racer | Hangar display scale and height | Model bounds, fitted to a standard size and set on the floor |
| racer | Pilot (puppet) scale | Puppet bounds fitted to the cockpit / `pilot` seat node |
| racer | LOD model, preview, standings portrait | Generated: decimated model, rendered preview, cropped portrait |
| racer | Engine sound pitch | `bumpMass` (retail's own rule) |
| racer | Ground probe | A fixed standard probe (constant, not from the model) |
| racer (tool only) | Cameras | Suggested from the `cockpit` node and model size, written into `racer.json` |
| track | Minimap and its density | The spline (retail draws the minimap from it) |
| track | Holo map model, scale, offset | Generated top-down from the model, fitted to the holotable |
| track | Suns | Directional lights in the glTF (`KHR_lights_punctual`) |
| track | Fly-by | A glTF camera with an animation, else a path along the spline |
| track | Fog colour | Skybox horizon colour |
| track | Draw distance, light-streak cull distance | Track size |
| track | Dust colour per surface | Average colour of that surface's texture |
| track | Planet holo and icon | A default sphere tinted with the track's colours |
| track | Splitscreen wide FOV | Dropped as a field (one Oovo special case); default for all |

## 3. `mod.json`

```json
{
  "schema": 1,
  "kind": "track",
  "slug": "lightningpirate.mute-city",
  "version": "1.1",
  "name": "Mute City",
  "credits": [{"name": "lightningpirate", "role": "track"}, {"name": "someone", "role": "textures"}],
  "license": "CC-BY-4.0",
  "source": "https://github.com/lightningpirate/mute-city",
  "game_compat": ">=1.0",
  "based_on": null,
  "requires_code": [],
  "tags": ["technical", "short"],
  "files": {
    "track.json":       {"sha256": "...", "size": 1820},
    "collision.gltf":   {"sha256": "...", "size": 40211},
    "model.gltf":       {"sha256": "...", "size": 902114},
    "textures/road.png": {"sha256": "...", "size": 48213}
  }
}
```

- **`kind`**: `track`, `racer`, `pilot`, `planet`, `variant`, `pack`, `language` or
  `campaign`.
- **`files`**: name to sha256 and size. Size feeds length checks and the download size.
- **`license`** (SPDX id) and **`source`** (URL) are optional; junkyard shows them, and a remix
  (`based_on`) should respect the original's license.
- **`game_compat`**: the game versions the package needs (`schema` is the file format version).
- **`requires_code`**: code plugins (`slug@hash`) whose actions, signals or stats the data uses.
  A sim-affecting plugin joins the race key and the multiplayer handshake. Content never
  depends on other content.
- **`slug`** = `<owner>.<name>`. It's a stable ID, not a credit line: the owner part doesn't change
  when ownership transfers.
- **Owner** = the account that first uploaded the package. Only the owner, and any co-maintainers
  they add on junkyard, can publish a new version. That's backend permissions, not format.
- **`credits`** = display only. Editing it doesn't change the content hash.
- **`based_on`**: optional credit link for a remix. A remix is a new slug under the remixer's
  account and stores only the files it changed.
- **`tags`**: optional list of lowercase words for junkyard search and filters. Display only,
  not hashed; junkyard suggests a common list. A themed collection of tracks ("map pack") is a
  campaign (§7).

### Race identity

**Content hash.**
- sha256 over the sorted `name:hash` lines of the kind's race files, where each race file's hash
  is of its **canonical form**: JSON (and a glTF's JSON) parsed and re-serialized canonically
  (RFC 8785: sorted keys, no whitespace, normalized numbers); binary buffers as is. Reformatting a
  file never changes identity. (The refined core's fingerprint over the parsed sim records is the
  later, build-independent form of the same idea.)
- Only tracks and racers have one. Pilots, planets, variants, packs and languages are look only
  and never enter records or the multiplayer handshake.
- Records, leaderboards and multiplayer key on it, never on `version`.
- **Legacy hashes:** junkyard and the live times boards already key published tracks on the
  converter's recipe (model + spline + ordered texture hashes + audio). Junkyard keeps that value
  as an alias for each existing version, so their records carry over; new versions use the race
  hash.

**Stock ids.** Stock content keeps the ids live records already use: `vanilla:track:NN`,
`vanilla:planet:N`, plus `vanilla:racer:NN` and `vanilla:pilot:NN`. Readable slugs
(`stock.boonta-training`, `stock.anakin`) are aliases. A stock track's legacy hash is the hash of
the retail model and spline entries actually loaded, as the times sidecar computes it today.

**Race settings descriptor** (the game-modes descriptor, locked 2026-07-04):
- One serializable object: `format_version`, `mode` + its params, a modifier list (sorted, deduped,
  each marked local or global), and the base settings. Its canonical form omits any value at its
  default, so adding an optional field later doesn't change old hashes. Its hash is the
  **settings hash**.
- Fields: `laps`, `mirror`, `racers` (field size, max 20: `swrScores[20]`), `ai_level`,
  `ai_spread`, AI tuning (rubberband strength, speed scale, blocking), catch-up (on and strength),
  pod collision, upgrade rules (per-player upgrades, upgrade budget), `flame_for_all`, player grid
  slot, AI form seed, `randomized` (randomizer seed: changes handling without changing any racer
  hash, so such runs are never comparable to normal ones), and `player` / `ai` modifier lists.
- The mode declares its metric (lap time, total time, place, time alive, laps done).
- Ranked boards exist for retail settings and curated presets (campaign entries count as
  curated); any other combination is playable but unranked.
- Free play with retail settings is the empty descriptor.

**Records key:** `(track slug, track hash, settings hash, upgrade class, category)`, matching the
live times identity `(slug, content_hash, mirror, laps, upgrades, category)` with laps and mirror
inside the settings hash. `category` = full track or a named skip/route. The racer (slug and hash),
upgrade levels and part health are stored with the run, not in the key; boards can filter by
racer (for example stock pods only).

**Replays, ghosts and validation runs** share one format (the replay roadmap's `.swrr`):
- Header: `format_version`, build id, architecture and FP mode (the build class), fixed-timestep
  on (required), capture rate, tier, then the race key (track, racer, settings hashes).
- The run starts at the countdown start and stores the full RNG state and animation state there,
  not just a seed.
- One from another track or racer hash, or another build class, doesn't load against this one;
  the game shows it as "other version" (Trackmania flags these the same way).
- A ghost is a store blob that the record references by hash.
- Verified runs also record the full active modlist hash and the build class.

**Multiplayer handshake:**
- Packages travel as slugs + hashes, never install-order indices.
- At join, players exchange `format_version`, known mode and modifier ids, and plugin
  `slug@hash` lists; the host refuses a client that lacks a required one.
- A player missing the track is offered its download before the race.
- A player missing another player's racer still races: remote pods are replayed from their
  owner's transforms, not simulated, so the local game only needs a look. It shows a stand-in
  stock pod in that player's livery and offers the download.
- Livery travels in the handshake; variants, pilots, packs and languages stay local.
- Packages that affect the race are pinned for the session; they're never silently updated.
- Sharing a modlist uses `slug@version#hash` lines.

**Loading is defensive** (content is untrusted):
- Size limits per file and per package (checked against `files` sizes), bounds on node, texture,
  trigger and spline counts, texture indices in range, the spline usable,
  `rules.point_to_point` checked against it. A failing package is rejected with a log line,
  before anything binds it.
- A package that crashes the game during load or its first race is quarantined (disabled until a
  new version arrives) and reported.
- **One validator:** a plain-Python package checker shared by the Blender add-on, a command-line
  tool and junkyard; the game runs the same checks in C.
- **Schema check:** readers accept `schema <= SUPPORTED` and ignore unknown fields. Never use
  `== 1` (the #316 trap).
- **Authoring check:** the game ignores unknown keys, but the tool (and a game log line) warns
  about any key it doesn't know or never reads, so typos and dead fields get caught. Revenge
  reads `ChariotWeight` from every pod and never uses it.
- **Display text** (names, descriptions, taunt text, variant labels) is a string, a map of
  language code to string (`"name": {"en": "Storm Runner", "fr": "Coureur d'orage"}`), or a text
  key (`{"key": "SCREENTEXT_497"}`, resolved through language packs). The game uses the player's
  language, then `en`, then the first entry. Menu names are capped at 31 characters (the
  authoring check warns). Pilot voice categories, a track's pre-race cutscene and its music can
  be language maps of files the same way, which fits our EFIGS voice and cutscene support.

## 4. glTF `extras`

Our custom data lives under one `swr` key in `extras`. The Blender add-on's "export as glTF" flow
writes it from its existing properties, splitting collision and visible geometry into the two
files. Stock Blender export drops registered props (tested), so the add-on writes them itself; a
hand-made or other-tool glTF just adds the same JSON.

| Where | `extras.swr` keys (from the add-on's property set) |
|---|---|
| collision node | `collidable`, `surface` (list of surface names, §2 Surfaces), `strict_spline`, `elevation`, `load_trigger` (24 ints), `not_racing` |
| trigger node (collision file) | `trigger` `{id, type, settings, flags, always_active, target: "<model node name>"}` |
| visible node | `fog` `{...}`, `lighting` `{...}`, `skybox` `{...}`, `light_streak` |
| material | `scroll` `[x, y]`, `flip`, `clip`, `blend_mode`, `flipbook`, `livery` `{mask, uv}`, `heat` `{mask, channel, signal, curve, intensity}` |
| racer part node | nothing needed: parts and sockets are found by node name (§2) |
| light (track) | suns are `KHR_lights_punctual` directional lights; `extras.swr.sun` `{scale, flare}` optional |
| camera (track) | the fly-by is a glTF camera with an animation |

The trigger `settings` fields are stored raw in the add-on today; each trigger type needs named
fields before this is final.

## 5. `animations.json` (ships first)

Animations work on stock pods with no new model, so they're the MVP.

```json
{
  "schema": 1,
  "drives": [
    {"parts": ["flap_r", "flap_l"], "signal": "steer",    "rotate": {"axis": "z", "range": [-20, 20]}},
    {"parts": ["fan_r"],            "signal": "throttle", "spin":   {"axis": "y", "rpm": [0, 900]}}
  ]
}
```

- `parts`: glTF node names. Stock pods get a slot-to-name table, so the same file can drive a
  stock model.
- `signal`: a named game value. The first set is what retail
  `swrRace_PoddAnimateSteeringParts` (0x00472a50) already uses, generalized from its per-pilot
  `switch`: 7 signals, 47 rotations. New signals (boost, heat, damage) get added by name later.
  Material effects (heat glow, §2) use the same signal names.
- The stock dump writes each stock pod's retail drives as an `animations.json`, so it reproduces
  retail exactly.

## 6. Stock content as packages

- The game dumps its own 25 tracks and 23 racers (plus the secret pods) as packages into the
  store, generated from the player's own install. These are the examples modders copy and what
  `inherit` and variants point at.
- Each stock track gets its own `collision.gltf` and `model.gltf` holding only its own subtree.
  Retail shares one model per planet and picks the live subtree with a collision mask by
  `planet_track_number` (0x10 / 0x20 / 0x40); the dump bakes that choice in.
- Each stock pilot becomes a pilot package, and each stock pod a racer package naming it as the
  default pilot.
- Jinn Reeso and Cy Yunga become separate racer and pilot packages. In retail they're a
  select-screen key combo that swaps rows 8 / 22 (Jinn also changes an engine offset, which lands
  in his `ground_probe`); how they unlock is a progression question (§7).
- Stock files hash the same on every install, so an upload that reuses a stock texture uploads
  nothing for it, and junkyard never hosts retail files. That needs the dump to be deterministic
  and versioned: every stock package records the dump tool version, and the same version always
  writes the same bytes.
- **Modified stock files:** the dump also records the hash of each retail source file it read
  (`data/lev01` and so on) and compares it with the known retail list. A modded install's stock
  packages are marked "modified stock", and records under `vanilla:` ids from it are refused.
- Stock names are written as text keys (§2, Language), since the Steam install ships English
  only.
- **Completeness test:** a stock package loaded back must race the same as retail (lockstep) and
  draw the same (texture_hash). If something can't be expressed, the format has a gap.

## 7. Progression and campaigns

- **Custom tracks, racers and pilots are always unlocked** in free play.
- Records and per-slug choices (variant, pilot, livery, unlocks) live in a sidecar keyed by slug.
  Retail's save stays byte-identical.

### Campaign kind

A campaign is an editable career: circuits of tracks, unlock rules, payouts, rewards and the race
settings each race uses.

```
<game>/assets/campaigns/<slug>/  mod.json  campaign.json  [sounds/]  [preview.png]
```

**What retail hard-codes** (standalone src): 4 circuits (`SWR_CIRCUIT_COUNT`) of up to 7 tracks
(`SWR_TRACKS_PER_CIRCUIT`, counts in `g_aTracksInCircuits`, order in `g_aTrackIDs`); each track's
favourite pilot (`g_aTrackInfos`), unlocked by winning there; the place needed to open the next
track (`swrObjHang_GetRequiredPlaceToProceed` @ 0x00440a00, read 2026-11-30: 4th or better, but
3rd or better on a circuit's last track and in Invitational); the `Winnings` table (4 places
x normal / fair / winner-takes-all); circuit names and intro sounds
(`swrObjHang_circuitIntroSfx`); progress as save-profile bitfields (`tracksUnlocked[3]`,
`beatTrackPlace[4]` at 2 bits per track, `circuitsCompleted` with bit 3 = Invitational unlocked,
`pilotsUnlocked` default 0x22e01, `truguts` default 400, pit droids, upgrades).

```json
{
  "schema": 1,
  "name": {"en": "Outer Rim Cup"},
  "start": {"truguts": 400, "pit_droids": 1, "upgrades": "stock",
            "racers": ["stock.anakin", "stock.teemto", "lightningpirate.zephyr"]},
  "payouts": {
    "fair":             [500, 300, 200, 100],
    "skilled":          [800, 400, 100, 0],
    "winner_takes_all": [1300, 0, 0, 0]
  },
  "settings": {"laps": 3, "racers": 12, "ai_level": "track"},
  "circuits": [
    {
      "id": "amateur", "name": {"en": "Amateur"}, "colour": "#4a90d0", "intro": "sounds/amateur.wav",
      "unlocked_by": null,
      "payout_scale": 1.0,
      "tracks": [
        {"track": "stock.boonta-training", "unlock_next_at": 4},
        {"track": "lightningpirate.mute-city", "unlock_next_at": 3,
         "settings": {"laps": 5, "mirror": true, "ai_level": 0.8,
                      "player": [{"stat": "maxSpeed", "op": "add", "value": -20}]},
         "medals": {"laps": 5, "total": ["4:31.500", "4:45.000", "5:10.000"]},
         "rewards": [{"racer": "stock.sebulba", "place": 1},
                     {"truguts": 500, "place": 3},
                     {"part": "stock.dual-20-pcx", "medal": "gold"}]},
        {"track": "lightningpirate.salt-flats", "settings": {"racers": 1}, "medal_by": "lap",
         "unlock_next_at": {"medal": "bronze"}}
      ]
    },
    {"id": "invitational", "tracks": [
      {"track": "stock.the-gauntlet", "unlocked_by": {"circuits_completed": ["amateur"]}},
      {"track": "stock.inferno", "unlocked_by": {"placed": {"circuits": ["amateur"], "place": 1}}}
    ]}
  ]
}
```

- **Tracks are soft slug references**, like `favorite_pilot`. A missing track shows as a locked
  "not installed" slot, so a campaign is never a load-time dependency. `mod.json` may list the
  slugs it uses as a *fetch hint*: the downloader offers to pull the missing ones from junkyard.
- **Goals: place, medal, or both.** Every unlock and reward takes a *goal*:
  - `place`: finish at that place or better (retail's only goal).
  - `medal`: beat a goal time (`bronze`, `silver` or `gold`).
  - Both keys in one goal = both must hold (win *and* gold). A list of goals = any one is
    enough (`[{"place": 1}, {"medal": "gold"}]`: win it or beat the clock).
- **Medal times come from the track** (its `medals`, §2). A campaign entry only picks which
  list counts (`medal_by`: `total` by default, or `lap`) and may override the times with its
  own `medals` (same shape).
  - The track's medals apply when the entry has no modifiers; its `total` times also need the
    entry's lap count to match. Otherwise the entry must set its own `medals`, and without them
    the entry has no medal goals (the authoring check warns if a goal needs one).
  - Like the track's, entry medals are goals, not race data: not in the settings hash.
  - Timing uses the race's own total and lap times (the values the results screen shows), so
    medals are exact under fixed-timestep physics.
  - The campaign saves its own best medal per entry with its progress (scoped like unlocks); the
    track list shows it next to the best place.
- **Unlocks and rewards:**
  - `unlock_next_at`: the goal to open the next track. A bare number means a place. Default 4;
    3 on a circuit's last track (finishing the circuit). The stock dump writes retail's values.
  - `rewards`: each reward has its goal (default `{"place": 1}`), so a pod can need a win while
    a trugut bonus only needs a podium and a part needs gold. Kinds: `truguts`, `racer`,
    `pilot`, `part`. A reward is given once, the first time its goal is met.
  - Without `rewards`, retail's rule applies: **1st** place unlocks the track's
    `favorite_pilot`.
  - `unlocked_by` on a circuit or a track entry: `circuits_completed` (finished the last track at
    its `unlock_next_at`), `tracks` (`[{"track": slug, <goal>}]`), `placed` (`{"circuits":
    [...], "place": n}`: every track in those circuits at that place or better) or `medals`
    (`{"circuits": [...], "medal": "gold", "count": n}`: n gold-or-better medals there; no
    `count` = all of them). Several keys = all must hold. This is the shape Galactic Racer's
    events use (`UnlockedBy` / `UnlocksWhenWon`).
  - Retail Invitational in this shape: finishing each of the first three circuits opens one
    Invitational track; 1st on all 21 non-Invitational tracks opens the fourth.
- **Unlocks are scoped to the campaign.** Each campaign has its own roster and progress:
  - The roster is `start.racers` plus what that campaign's rewards have given. Default when
    `start.racers` is left out: every installed racer.
  - To lock a racer, leave it out of `start.racers` and give it as a reward. It stays locked in
    that campaign even if the player has it in retail, free play or another campaign.
  - Unlocks earned in a campaign stay in that campaign; they never reach free play or other
    campaigns.
  - The stock campaign keeps retail's unlocks (and so retail's free-play roster, which reads the
    same save). Custom racers are always unlocked in free play.
  - Pilots work the same way through `start.pilots` and `pilot` rewards. Left out = every
    installed pilot (they're cosmetic, so most campaigns won't lock them).
- **Payouts** are named place tables with a per-circuit scale; the player picks the mode per race
  as in retail.
- **Points championships** (from Race TV): a circuit can set `"scoring": {"points": [10, 8, 6, 5,
  4, 3, 2, 1]}`. Each race awards points by place; the circuit's standings decide its winner, and
  `circuits_completed` / `placed` goals then read the championship place.
- **No caps:** any number of circuits and tracks. A race's field is still at most 20 racers.
- **Shop:** Watto's parts and prices stay global in v1. A later `shop` block can give a campaign
  its own inventory and prices.

**Race settings.** A campaign can set custom race settings: a campaign-wide `settings` block,
overridden per circuit and per track entry.
- The fields are the race settings descriptor's (§3): laps, mirror, field size, AI level
  (`"track"` = the track's own, or a number) and tuning, catch-up, collision, upgrade rules, and
  modifier lists (the modifier shape, §2) for `player` and `ai`, e.g. handicaps, a top-speed cap
  or a no-boost rule.
- **Records:** settings are race data, so each race keys on the records key (§3) with this
  entry's settings hash. Retail's options (laps, mirror) keep their usual records; any other
  setting gives the run its own board, named after the campaign entry.
- **Multiplayer:** the descriptor travels in the session handshake with the track identity, so
  every player races the same rules.
- Stock paths keep retail's exact behaviour when a setting is at its retail value.

**Saves:** the stock campaign uses retail's save, byte-identical. Custom campaigns keep progress
in the sidecar keyed by campaign slug (truguts, pit droids, parts, roster, best place per track,
circuits completed), so several can run side by side without sharing anything.

**Stock dump:** retail's own career is written out as `stock.campaign`. Completeness test: playing
it must unlock, pay and progress exactly like retail. Retail rules read from src 2026-11-30
(`swrRace` results screen): next track at 4th or better (3rd on a circuit's last track and in
Invitational); a circuit's first completion jumps to its Invitational track; 1st on all 21
non-Invitational tracks opens the fourth; the favourite racer unlocks on 1st only (retail quirk:
favourite pilot id 2 only unlocks on track index 1, which the dump writes as one plain reward).

**Editing:** by hand (one JSON of slugs and numbers: reorder stock tracks, drop a custom track
into Amateur, make a hard-mode remix) or, later, a circuit builder in the hangar that writes
`campaign.json` from the installed tracks.

## 8. Hosting

- Junkyard holds the catalog (slug, versions, owner, co-maintainers, credits) and the hash store.
  Uploads go through the #314 Discord sign-in.
- A zip anyone shares installs exactly like a download: unpack, hash, move into the store, keep
  the `mod.json`.
- **Track uploads need a validation run** for the uploaded hash. Junkyard re-runs it on the x86
  oracle build class before listing the version. That needs the standalone sim (swe1r-recomp)
  running headless on the server; until then, the game checks it on download and shows "not
  validated" on failure.
- Junkyard runs the shared validator (§3) on every upload and rejects with the full problem list.
- **Trust tiers** (from the modding API roadmap): junkyard-hosted and validated; and "local,
  unverified" for shared zips and folders. A signed index or a mirror (a git index, mod.io) can
  come later; the package format doesn't change.
- Moderation and takedown: backend question, outside this spec.

## 9. Where it gets built

Implement the format once in standalone `swe1r` through `refined/` (track and racer registries).
The retail DLL reads the same packages through the track interface in `TRACK_PR_RESTACK_PLAN.md`,
with its workarounds in their own files.

**Order:**
1. `animations.json` on stock pods.
2. Stock dump plus the completeness test.
3. Track packages (glTF plus extras), the legacy converter and hash aliases.
4. Racer and pilot packages.
5. Planets, variants (transmog included), packs and languages.
6. Campaigns (stock dump first, then custom).
7. Junkyard upload and download.

## 10. Checked in src (2026-11-28) and still open

Checked against the standalone src, which matches retail in lockstep on all 25 tracks, so these
hold for retail.

**Checked:**
1. **Fog and draw distance:** presentation. `swrObjJdge_SetupTrackEnvironment` sends fog to
   `rdModel_SetFogEnabled` and `swrRender_SetFogParameters`. `drawDistance` and
   `nearClipDistance` are read only by `swrViewport_SetCameraParameters`.
2. **Weather:** presentation. Particles spawn with `swrUtils_Rand` outside the physics tick, so
   under the RNG split they use the cosmetic stream (§1).
   - The SNW/NSNW region tags that switch weather on and off are collision surface tags, so they
     sit in `collision.gltf`. That's harmless; it just means moving them starts new records.
3. **Pod sockets:** see "Engine positions: sockets vs ground probe" in §2. Retail offsets read
   from `swrRacer_PodVisualData` @ 0x004c7088 (2026-11-29).
4. **Cockpit transform:** presentation. `cockpitXf` is touched only by:
   - the pod animators (`PoddAnimateEngines`, `AnimateEngineWobble`, `AnimateSpinoutEngines`,
     `ApplyPartSinkOffset`, `PoddAnimateVariousThings`);
   - `swrObjTest_F3`, which copies it onto part nodes;
   - the first-person camera.

   `engineXf` was checked on #437: outside drawing, only scrape-spark placement uses it.
5. **Hard-coded values sweep:** about 45 per-track and 60 per-racer sites in src, each classed as
   race or look. They're folded into §1, §2, §6 and §7 above.
6. **Trigger FX props:** presentation.
   - `swrObjTrig_LoadAndInitializeTriggerModels` puts them in their own scene slot
     (`someRootNodeChildNodes[4]`). Pod collision walks only the track root (`judge->unk30`, the
     `collisionModel` passed to `swrRace_Init`), so the props can't be hit.
   - The handlers (`HandleCrashHitTrigger`, `HandleTrigger108`, `SpawnEarthquakeShake`) only place
     the props and toggle their visibility (`flags_1`). The race effects (thrust loss, the RNG
     draw) come from the trigger itself, which is in `collision.gltf`.
7. **Dust kick-up:** presentation. `'Toss'` objects are only dust kicks (16-slot pool, one
   spawner), and their functions draw no RNG and touch no race state.
8. **`beachanim_vlec` (Baroonda):** an animated visual model, so it's a glTF animation in
   `model.gltf`.
9. **Visual-row `unk64[2]`:** nothing reads it; it doesn't go in the format.
10. **Neva Kee special cases:** all presentation (§2, fused engines).
    `swrRace_ApplyEngineProximityPush` uses the shadow-node footprint, but only to place scrape
    sparks.
11. **Plume styles:** `updateExhaustPlume` switches on pilot id 4/6/16 (`steady`) and 8/10
    (`still`).

**Open:**
12. `spline.json` format: points plus links, using the swrSpline field names; not written yet.
13. The select screen's `flag2_part` frame (0.025 + 0.05 × racer id): what it shows, so it can
    get a `look.json` field.
14. Text encoding: UTF-8 files mapped to the game's font (CP-1252 bitmap fonts today, the SDF
    font path later); the localization roadmap leaves this open.
15. `boost_hint`: a reserved sim field in the frozen schema; its meaning needs reading in src
    before it gets a definition.

**Later (ideas from Racer Revenge, 2026-11-30):**
16. **AI personality:** an optional `ai` block in `racer.json` (aggression, how often it repairs,
    preferred line), like Revenge's `podNN.ai`. Needs a hook in the AI code first; retail AI
    has no per-pod personality.
17. **Hand IK:** `hand_l` / `hand_r` need new puppet code (retail puppets play fixed
    animations); until then the nodes are read but unused.
18. **Upgrade categories driving other stats** (see Upgrades in §2).

**Later (ideas from the Galactic Racer datamine, 2026-11-30):**
19. **Engine sound sets:** a named, shareable set of loops by speed band (idle, low, mid, high,
    top, boosted) plus an exhaust layer, instead of retail's one pitched loop.
20. **Mix parts between pods:** e.g. one pod's engines on another's cockpit, as a look pick.
    Sockets already make this possible (Galactic Racer assembles podracers from part slots too,
    though it locks them).
21. **Wear masks:** a per-part mask (curvature, chips, occlusion) for grime and scuffs on top of
    the livery.
22. **Event rules** (`when <event> -> <action>(params)`, as Galactic Racer's traits and affixes
    use) for game-mode Rules, built on the modifier shape.

**Later (ideas from Trackmania, 2026-11-30):**
23. **Game-mode compatibility:** a game mode lists the track features it needs (branches, a
    finish, trigger kinds) and the track list hides tracks that lack them, like Trackmania's
    map types.
24. **Curation on junkyard:** awards, and picked tracks (a "track of the week") shown in-game.
25. **Racer validation:** a racer package could ship a validation run on a stock track, to prove
    it finishes and to give it a reference time.
26. **AI on per-pod stats:** the AI roadmap's option to have AI pods use their own handling and
    upgrades instead of the shared AI profile (§2, AI pods); a racer's handling would then shape
    AI too.
