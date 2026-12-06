# Agent instructions

## Meta-rule

**ALWAYS look for the existing pattern before writing anything new.** New code should mirror the closest existing script in the place, not invent a new shape. Search first (explore the data model through the Studio MCP), code second.

## Source of truth

- `MVP.md` is the game spec, split into modules **M0 to M10**. Read the module you are asked to work on **before** writing anything.
- Work **only on the requested module**. Respect its "Périmètre" and "Hors périmètre". If the task needs another module, stop and ask.
- Do **not** settle the "Questions ouvertes" of `MVP.md` on your own: ask the user.

## Scope

- **Minimal diff.** Prefer the smallest change that satisfies the request — don't refactor unrelated scripts, rename things "on the way", or move instances around.
- Never edit a script owned by the other dev without asking (see ownership below).
- If the task drifts, ask before expanding scope.

## Stack

Roblox Studio, Luau, Team Create (2 devs, one shared place), Studio MCP server connected to Claude Code. The place lives in Studio, **not on disk**: this Git repo only holds the docs (`README.md`, `MVP.md`, `AGENTS.md`, `CLAUDE.md`). No Rojo.

## Tools (Studio MCP)

- Explore the data model and read scripts before changing them.
- `execute_luau` — run Luau in Studio (always pick the right datamodel: Edit, Client or Server).
- `start_stop_play` — start/stop a playtest.
- `console_output` — read the logs while the game runs.
- If several Studio instances are open, target the right one (`list_roblox_studios`, `set_active_studio`).
- The MCP can modify the open place: only touch what the task requires, never delete instances you did not create.

## Done criteria

- **Do not test.** No playtests (`start_stop_play`), no screenshots, no verification passes: just build what is asked. The devs test themselves.
- The cross-platform requirements below still apply to what you build (bindings, responsive UI); you just don't verify them.
- If a build step fails (no Studio connection, MCP error, Luau error…), report the failure — do not claim completion.

## Architecture — module per domain

Each `MVP.md` module owns one domain. Same module name in every container of the place:

```
ServerScriptService/<Module>/        # server logic: <Name>Service (ModuleScript) + one init Script
ReplicatedStorage/Shared/<Module>/   # types and code used by both sides
ReplicatedStorage/Config/<Module>    # data and balance values (ModuleScript)
ReplicatedStorage/Remotes/<Module>/  # RemoteEvents / RemoteFunctions of the module
StarterPlayer/StarterPlayerScripts/<Module>/   # client: <Name>Controller (ModuleScript)
StarterGui/<Module>/                 # UI of the module
Workspace/Maps/<Level>               # level models, built by hand
```

| Module | MVP.md | Domain |
|---|---|---|
| `Lobby` | M1 | Lobby, party creation (player count, friends only), reserved servers |
| `Narration` | M2 | Intro, boss NPC, on-screen dialogues |
| `Gameplay` | M3 | Rooms, task counter, timer, rewards |
| `Minigames` | M4 | Zoomed cleaning minigames, weight carrying |
| `Tools` | M5 | Tool families, tiers, stats, upgrades |
| `Shop` | M6 | Shop, coins, gamepass |
| `Progression` | M7 | Level chain, infinite loop |
| `Persistence` | M8 | DataStore |
| `Interface` | M9 | Shared UI, input abstraction |

Module M0 (vision) and M10 (art/audio) have no code.

### Dependency direction

A module only depends on the modules listed here, and on `Shared`:

- `Gameplay` → `Tools`, `Minigames`, `Shop` (pays task rewards into the coin wallet)
- `Minigames` → `Tools`, `Interface`
- `Shop` → `Tools`, `Persistence`, `Interface`
- `Progression` → `Gameplay`, `Shop`, `Persistence`
- `Narration` → `Interface`
- `Lobby` → none (entry module)
- `Tools` → `Interface` (input mode for key hints)

Don't introduce a new module → module dependency without adding it here first.

## Server vs client

- **The server is authoritative** for everything that matters: coins, purchases, task validation, tool ownership, level completion, saving. The client only displays and sends inputs.
- Never trust a RemoteEvent argument: validate type, range and permission on the server.
- Gamepass ownership is checked on the server.
- Parties run on a **separate reserved server** (TeleportService); the lobby never runs gameplay.

## Data in config, never hard-coded

Prices, coin gains, speeds, carrying capacity, tool stats, level contents, dialogue lines: all in `ReplicatedStorage/Config/<Module>`, so balancing never requires touching the logic. Dialogues are data too (easy to edit).

## Naming is wiring

- Server modules end with `Service`, client modules with `Controller`, data modules with `Config` — PascalCase, one responsibility per script.
- Cleanable tasks in a map are **tagged with `CollectionService`** (one tag per task type); the task counter (`X/Y`) is computed from the tags, never typed by hand.
- Remotes are named `<Verb><Noun>` (`StartParty`, `BuyTool`) and live in `Remotes/<Module>`.

## Cross-platform — mandatory for every feature

A feature is not done without its logic **and** its UI **and** its controls for PC, mobile and console:

- One action = one binding per platform, declared in `Interface` (e.g. via `ContextActionService`). No feature reads keys directly.
- Minigames must work with mouse, finger drag and gamepad stick.
- UI is responsive: scales for small phone screens and for TV, reachable touch targets, no hover-only interaction.

## Saving rules (M8)

- Progress is saved **only when a level is completed**. Leaving mid-level = start the level over and lose what was gained in it.
- Handle DataStore errors (retry), never overwrite existing data with an empty value.

## Language

UI text and dialogues are written **directly in French** in the data modules. Code identifiers and comments are in English.

## Tests

The project has no automated tests. Don't add test scripts unless asked.

## Code style

- Comments only for non-obvious WHY — a hidden constraint, subtle invariant, workaround. Don't narrate what the code does.
- Don't create README / doc files unless the user asks for them.
- Prefer editing existing scripts over creating new ones.
- Don't leave debug `print` calls in finished code.

## Ownership

| Dev | Modules |
|---|---|
| *À remplir* | *À remplir* |
| *À remplir* | *À remplir* |

## Git — non-negotiables

The repo only contains the docs. Rules every agent must respect:

- **Never** `--no-verify`, `git push --force`, `git reset --hard`, or amend a pushed commit.
- **Never** commit or push without being asked.