# Relativity — Escher Gravity Coin-Tag Game

A coin-collecting hide-and-seek and tag game built in strict typed Luau for Roblox, set inside procedurally generated M.C. Escher-inspired room networks where **"down" is local, ever-changing, and negotiable**.

See [`GAME_DESIGN.md`](./GAME_DESIGN.md) for the complete spatial, procedural, and gameplay design specification.

## Controls (Roblox Studio Playtest)

| Input | Action |
| ----- | ------ |
| `WASD` / Arrow Keys | Walk along your current local gravity plane (horizon-preserved across `90°` stairs) |
| `Right Mouse Drag` + `Wheel` | Orbit & zoom camera in your local gravity frame |
| `Left Shift` | Sprint (emits local Gravity Echo ripples) |
| `Space` | Jump along local `Up` (press mid-air near an orthogonal wall to trigger **Gravity Leap**) |
| `Q` or `F` | **Gravity Leap** (`4.0s` cooldown — claim an adjacent orthogonal walkable surface as `Down`) |
| `C` or `Left Ctrl` | Toggle silent crouch |
| `1` + `Left Click` | Equip & activate mode-specific ability in Roblox's canonical hotbar (`Decoy Chime`, `Polarity Snare`, `Echo Pulse`, `Crown Sense`) |
| `M` | Open / close the **Game Modes & Rules** popout menu (mode descriptions, mode switching, new seed, camera comfort) |

## Game Modes

- **Solo Heist (`1p` default):** Collect Trail & Keystone coins, unlock 2-axis Relativity Vaults, bank at Sundial Shrines to open the Exit Prisms, and evade graph-navigating **Pendulum Wardens**.
- **Crown & Coin (`2–3p` default):** Bounty tag where the Crowned Seeker cannot score coins and must tag a Runner to pass the Crown and steal `50%` of their unbanked coins.
- **Escher Hunt (`4–12p` default):** Asymmetric hide-and-seek tag where tagged Runners enter an Atrium Prism Cage and teammates free them via an *orthogonal* gravity release plate.
- **Relativity Infection:** Tagged Runners convert into Seekers on an orthogonal gravity axis while surviving Runners earn `2x–3x` coin multipliers.

## Toolchain & Standard Commands

All CLI tools are pinned in [`rokit.toml`](./rokit.toml). Install or sync them with `rokit install`.

| Script | Purpose |
| ------ | ------- |
| `.\scripts\check.ps1` | Run StyLua format check, Selene lint, Rojo sourcemap, and Luau LSP strict type analysis (`-Fix` to format) |
| `.\scripts\test.ps1` | Run headless Lune unit tests (`GravityMath`, `WorldGenerator` 200-seed 5-invariant audit, `MatchRules`, `WardenBrain`) |
| `.\scripts\build.ps1` | Generate `sourcemap.json` and build `build/game.rbxl` |
| `rojo serve` | Live-sync `src/` into Roblox Studio for visual playtesting |

## Repository Layout

```text
.
├── GAME_DESIGN.md                  # Full game design & connectivity invariant spec
├── AGENTS.md                       # Project coding standards & verification rules
├── src/
│   ├── shared/                     # Pure --!strict Luau modules (headless Lune-verified)
│   │   ├── Types.luau
│   │   ├── Rng.luau
│   │   ├── GravityMath.luau
│   │   ├── RobloxAdapter.luau
│   │   ├── RoomArchetypes.luau
│   │   ├── StateGraph.luau
│   │   ├── WorldGenerator.luau
│   │   ├── MatchRules.luau
│   │   └── WardenBrain.luau
│   ├── server/                     # Authoritative Roblox server services
│   │   ├── init.server.luau
│   │   ├── WorldBuilder.luau
│   │   ├── MatchService.luau
│   │   └── WardenService.luau
│   └── client/                     # Custom gravity movement, camera, FX & HUD
│       ├── init.client.luau
│       ├── GravityController.luau
│       ├── EscherCamera.luau
│       ├── PerceptionFX.luau
│       └── HudController.luau
├── tests/                          # Standalone Lune test suites
└── scripts/                        # Automation entry points
```

## Documentation & Releases

- **Player Guide:** [`COGNOTIK.md`](./COGNOTIK.md)
- **Repo & Toolchain Guide:** [`TOOLCHAIN.md`](./TOOLCHAIN.md) *(setup, `rojo serve`, Lune tests, `.rbxl` builds, and releasing)*
- **Latest `.rbxl` Release:** [GitHub Releases](https://github.com/SimiaCryptus/relativity/releases)
