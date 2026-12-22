# Data-driven content layer: design

Status: draft for discussion, 2026-12-22. High level only.
Detail lives in the per-subsystem docs listed at the end.

## Goal

Turn the game's hard-coded content into named data, so a mod is a folder of files and never a code patch.

## The idea

- Everything the game hard-codes by index (track 12, pilot 5, planet 3, trigger type 202) becomes a **named record**.
- The stock game is the first set of records. Mods add more.
- Game code reads records. It never asks "which planet is this?".
- Behaviour is data too: a trigger is a short list of **actions** from a shared vocabulary.
- Code mods are the exception. They add new actions, not new content.

## Rules

### Retail first

1. **No mods installed means retail.** Proven by replaying recorded races, not assumed.
2. **Every departure from retail is a named option, off by default.**
3. **Stock content is data.** It is generated from the game's own tables and never edited by hand.

### Names

4. **Everything has a name.** Stock names are reserved. Mod names are `<owner>.<name>`. Mod data never uses numeric indices.
5. **Adding is always allowed. Replacing stock is never silent.** (How replacing works is open, see below.)
6. **Content never depends on other content.** Shared files are stored once, by hash. Content may depend on code.
7. **Every record knows its owner.** Disabling a mod removes exactly what it added.

### Race and look

8. **Every track and racer is split into race files and look files.**
9. **Race code reads only race data.**
10. **Look code never touches the game's randomness.** Three streams: game, cosmetic, mod.
11. **Race values are never guessed.** Look values may be derived from the model when missing.
12. **Race identity is a hash of the race data.** Records, replays and multiplayer key on it. Look-only content never enters it.
13. **"Is this still retail?" is computed** from what is loaded. A mod does not get to declare it.

### Behaviour

14. **A trigger is `when` / `do` / `after`**: conditions, a timed list of actions, and what happens after it fires.
15. **One vocabulary.** Triggers, surfaces and race modifiers share the same actions, conditions and targets.
16. **Stock behaviour uses the same vocabulary** as mods. Nothing is special-cased for retail except named quirks.
17. **Every action declares three things:** changes the race, uses randomness, local only.
18. **New actions come only from code plugins**, through the same registry the stock actions use.

### Safety

19. **Content is untrusted.** Validate at load, reject with a log line, never fail mid-race.
20. **Unknown fields are ignored by the game and flagged by the tools.**
21. **Nothing changes during a race.** Changes apply at the next load.
22. **A package that crashes the game is disabled** until it is updated.

### Lifetime and multiplayer

23. **Three layers:** stock, installed packages, the current track's own package. Track content is dropped at unload.
24. **Packages travel as name plus hash.** Race-affecting packages are pinned for the session.
25. **Missing look content never blocks a race.** A stand-in is shown and the download is offered.

## What a modder can make

| Kind | What it is | Affects the race |
|---|---|---|
| Track | Collision, spline, rules, triggers, plus its look | Yes |
| Racer | Handling, part layout, cameras, plus its look | Yes |
| Pilot | Name, voice, puppet, portrait. Sits in any pod | No |
| Planet | A preset a track can inherit: sky, fog, music, icon | No |
| Variant | Replaces look files of one track or racer: weather, HD, skins | No |
| Pack | Replaces stock look assets: sprites, fonts, UI, sounds | No |
| Language | Text, voice and cutscenes for one language | No |
| Campaign | Circuits of tracks, unlock rules, payouts, race settings | Settings only |
| Trigger list | A new behaviour built from existing actions | If its actions do |
| Code plugin | New actions, conditions or targets | Declared per action |

## What the Rust rewrite changes

The layer was designed as C code sitting between the faithful C game and the hook DLL. OpenSWE1R replaces that picture.

- **Home.** The layer lives in the Rust game's `World`, not in a third C layer. No hooks, no retail addresses, no per-function "sacred" tiers.
- **Proof of rule 1.** Rust is behaviour-equivalent to retail, not bit-exact. "Retail" means the Rust lockstep references pass with every option off.
- **Records are Rust types.** One type definition gives the loader, the stock dump, validation and the debug UI.
- **Handles, not pointers.** Records are reached by typed ids, which is already a standing Rust rule.
- **Rust's standing rules already match:** vanilla stays buildable, platform changes stay apart from gameplay changes, and code that data can select is never dead code.
- **The C docs stay useful as the inventory** of what retail hard-codes: every planet and pilot ladder, every trigger broken into actions. Their C build steps do not.

## Rules still to settle

1. **Replacing stock.** One doc allows an explicit override of a stock record. The package spec forbids it: a race change is a remix under a new name, a look change is a variant. Pick one.
2. **Stock naming.** `core.*`, `vanilla:track:NN` and `stock.*` are all in use. Pick one scheme and keep the rest as aliases.
3. **Where it gets built.** Rust only, or does the C layer and the hook DLL get part of it?
4. **Who may add actions.** Native plugins only, or a sandboxed script as well?
5. **Which rule sets allow race-changing mods:** solo, lobby, ranked.
6. **Comparability.** Are Rust-build runs ranked together with retail runs?
7. **Trigger timelines.** Sequence only, or branching?
8. **Trigger variables.** Per race only, or kept across a campaign?

## Detailed docs

| Doc | Covers |
|---|---|
| `MOD_PACKAGE_SPEC.md` (roadmaps branch) | Package format, kinds, race identity, campaigns, hosting |
| `refined/core/README.md` | Registries, loader, layering, fingerprint, events |
| `refined/tracks/README.md` | What retail keys on planet and track numbers |
| `refined/pods/README.md` | What retail keys on the pilot index |
| `refined/swrObjTrig/README.md` | Triggers as action lists, retail types decomposed |
| `openswe1r-rust/ROADMAP.md` | The Rust rewrite and its standing rules |
