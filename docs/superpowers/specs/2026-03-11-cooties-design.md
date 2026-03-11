# Cooties — Game Design Spec
**Date:** 2026-03-11
**Engine:** Godot 4.6 (top-down 2D, GL Compatibility, Jolt Physics)
**Players:** 4, online multiplayer

---

## Concept

4-player online game of hot-potato elimination. One player is infected with "cooties." They must physically tag another player to pass the infection before a 10-second timer runs out — or they turn to stone and are eliminated. When a player stones out, a bug flies to the next victim determined by a real-time Rock-Paper-Scissors popup. Last player standing wins.

---

## Core Loop

1. **Match start** → RPS popup for all 4 players → loser is infected first
2. **Infected player** has 10 seconds to run into (overlap) another player → passes infection, cures themselves
3. **If timer expires** → infected player turns to stone (eliminated) → bug fly-out animation → RPS popup for remaining players → loser is infected next
4. Repeat until 1 player remains → **winner**

---

## RPS Mechanic (Duck / Jump / Stand)

- Popup appears for all remaining players simultaneously
- **3-second countdown** to input; no input = treated as last to input
- Winning relationships: `jump beats duck` → `duck beats stand` → `stand beats jump`
- **Loser** of RPS gets infected (or receives the bug)
- **Tiebreaker:** If multiple players pick the same losing choice, whoever inputted it *last* (slowest reaction) gets the bug — faster input wins the tie, no extra round
- Used at match start (all 4 players) and after each stone-out (remaining players only)

---

## Visibility — Radar Blips

- Full camera view of local surroundings; no fog of war
- All players shown on a **minimap** as anonymous blips — identity and infection status not visible
- **Directional audio** pulses louder as the infected player approaches — sound is the primary danger cue
- Players cannot visually identify who is infected from the main view or minimap alone

---

## Map & Terrain

Top-down arena with three terrain zones. Each zone spawns environmental enemies as hazards that affect movement and positioning:

| Zone | Enemy Type | Hazard Effect |
|------|-----------|---------------|
| Water patches | Swimming enemies | Slow players crossing water |
| Open land | Walking enemies | Chase and impede nearby players |
| Canopy/elevated | Flying enemies | Swoop across zone boundaries |

- Terrain creates natural chokepoints and hiding opportunities
- Infected player can use enemy zones to herd survivors into bad positions
- Enemy sprites already exist in `art/` (flying, swimming, walking — 2 frames each)

---

## Player States

| State | Description |
|-------|-------------|
| Healthy | Normal movement, avoid infected player |
| Infected | 10s timer active, must tag another player |
| Stone | Eliminated, frozen in place, triggers bug animation |

---

## Online Multiplayer

- 4-player lobby with host-starts-match flow
- Authoritative server resolves: infection state, 10s timers, RPS input timing and outcome
- All clients see: stone animations, bug flight path, RPS popup and result
- RPS input timestamps sent to server; server determines winner/loser by arrival time for tiebreaking

---

## Assets (existing)

| Asset | Use |
|-------|-----|
| `playerGrey_up1/2.png` | Player idle animation |
| `playerGrey_walk1/2.png` | Player walk animation |
| `enemyFlyingAlt_1/2.png` | Flying zone hazard |
| `enemySwimming_1/2.png` | Water zone hazard |
| `enemyWalking_1/2.png` | Land zone hazard |
| `gameover.wav` | Stone-out / elimination sound |
| `House In a Forest Loop.ogg` | Background music |
| `Xolonium-Regular.ttf` | UI font (HUD, RPS popup, timer) |

---

## Out of Scope (v1)

- Spectator mode after elimination
- More than 4 players
- Custom arenas / map editor
- Player cosmetics
