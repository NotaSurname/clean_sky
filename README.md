# ☁️ Clean the Sky!

A multiplayer cleaning simulator for Roblox. A mysterious factory has polluted the sky: the clouds are grey and dirty, and the sun has disappeared. Players fly through the sky and vacuum the pollution away, layer by layer, from the rooftops all the way to space.

> **Status:** MVP design. The full specification lives in [`MVP.md`](./MVP.md).

---

## 🎬 The concept

The sky is covered in smog, soot and smoke. Armed with a vacuum and a jetpack, you clean the clouds, sell what you collected, and upgrade your gear to reach higher and dirtier layers. Cleaned clouds turn white and shiny. When a zone reaches 100% clean, the sun comes back and a rainbow appears.

Same satisfying formula as *Clean the Moon* and *Clean all the leaves*, with a shared multiplayer sky.

---

## 🔁 Core loop

1. **Vacuum** the pollution from the clouds (smog, soot, smoke…).
2. **Return to the station** when the tank is full, and sell.
3. **Spend your money** on upgrades (vacuum, tank, jetpack, pets, spells).
4. **Go higher**, where the pollution pays more.

---

## 👥 Multiplayer

- **One shared sky per server** (12 to 20 players). No private islands.
- Pollution **comes back in waves** (a factory keeps spitting smog), so there is always something to clean.
- A **server-wide bar** shows how clean the sky is: `Server sky: XX% clean`.
- At **100%**, the whole server gets a reward, then a new wave starts.
- Everyone is **paid for what they vacuum** themselves (no stealing).
- **Best cleaner** leaderboard per server.
- Private servers available.

---

## 🛠️ Upgrades

| Category | Progression |
|---|---|
| **Vacuum** (suction speed) | Straw → Hand fan → Pocket vacuum → Wind cannon → Portable tornado → Celestial vacuum |
| **Tank** (capacity) | Plastic bag → Jerrycan → Balloon → Airship → Cloud tank |
| **Jetpack** (max height) | Balloons → Umbrella → Jetpack → Wings → Rocket |

The jetpack has limited fuel: it is the main constraint, you have to come back down. Clean clouds act as **trampolines**.

---

## 🌍 Zones (bottom to top)

1. **City sky**: grey smog, pigeons (beginner zone)
2. **Mountain sky**: storm clouds, stunning lightning
3. **Plane layer**: kerosene trails, planes to dodge
4. **Sunset sky**: orange and pink pollution
5. **Upper atmosphere**: soiled auroras, strong wind
6. **Edge of space**: the source of the pollution

Higher zones need a better jetpack and pay more.

---

## 🐦 Pets

Sky creatures that vacuum for you or boost your earnings: sparrow, seagull, eagle, living cloud, phoenix, cloud dragon (legendary). Hatched from **cloud eggs**.

---

## 🗺️ Roadmap

**Version 1**

- 2 zones: City and Mountains
- Cloud vacuuming (grey to white), synced for the whole server
- Returning pollution waves
- Server "% clean" bar and a reward at 100%
- Tank and selling station
- 3 upgrade categories (~5 levels each)
- Jetpack with fuel
- Player data saving
- 3 to 4 simple pets
- Server leaderboard

**Later:** one new zone per update, journal pages and the hidden floating factory (story), server events (pollution storm, golden cloud, thunderstorm), team bonus, gamepasses and Robux pets, codes at like milestones.

---

## 🧱 Project structure

The game is split into independent modules described in [`MVP.md`](./MVP.md):

| Module | Content |
|---|---|
| M0 | Vision and pitch |
| M1 | Server and shared sky |
| M2 | Vacuum (core gameplay) |
| M3 | Pollution waves and clean bar |
| M4 | Tank and selling station |
| M5 | Upgrades |
| M6 | Jetpack and flight |
| M7 | Zones |
| M8 | Pets |
| M9 | Leaderboard |
| M10 | Data saving |
| M11 | Interface |
| M12 | Art and audio |
| M13 | Post-V1 (events, story, monetization) |

### Who works on what

| Dev | Modules |
|---|---|
| *To fill in* | *To fill in* |
| *To fill in* | *To fill in* |

---

## 🧰 Tech

- **Roblox Studio** and **Luau**
- **Team Create** to work together on the same place
- **Studio MCP server** connected to **Claude Code** for AI-assisted development

---

## 🚀 Getting started

1. Clone this repository.
2. Open the place in Roblox Studio (Team Create enabled, invite your teammate).
3. In Studio: **Assistant ⟩ … ⟩ Manage MCP Servers**, enable **Enable Studio as MCP server** and connect Claude Code with Quick connect.
4. Run Claude Code in the cloned repo: it reads `AGENTS.md` / `CLAUDE.md` and `MVP.md`.

---

## 📁 Repository files

| File | Purpose |
|---|---|
| `README.md` | Game and project overview (this file) |
| `MVP.md` | MVP specification, module by module |
| `AGENTS.md` | Working rules for AI agents |
| `CLAUDE.md` | Claude Code entry point |

---

## 🤝 Collaboration rules

- One module, one owner. Don't edit the other dev's scripts without talking first.
- The server is authoritative: money, purchases and vacuuming are validated server-side.
- Balance values (prices, speeds, capacities) live in config modules, never hard-coded.
- Publish and check Studio version history before big changes.