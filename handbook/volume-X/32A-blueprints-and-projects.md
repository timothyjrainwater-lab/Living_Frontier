# 32A — Universal blueprints and construction projects

**Status:** Qualification, layers, and D′ blockers ratified. **Adaptive A/B/C not ratified.** Commerce, engineer, terrain stamp OPEN.

## Qualification (player-created)

Executable player blueprints originate only from an instance that was **constructed** (not a pointed-at ruin), **exists**, and **passes 01.08**.

Experiment → finish → validate → document → delegate.

**Authored (shipped)** blueprints are qualified by handbook validation so Q16 history can build towns.

Qualification **≠** portability. A narrow-river proof does not stamp a wide river.

## Layers (player save)

| Layer | Default | Content |
| --- | --- | --- |
| Structure | Always on | Units, supports, openings, materials, masses, load class |
| Furniture | Off unless chosen | Extra BOM |
| Workshop equipment | Off unless chosen | Stations/tools; extra skills |
| Site preparation | Off unless chosen | **Tasks** (flatten, cellar) — **not** a voxel clone of the hill |

## Blockers (D′)

Resume when the **condition** changes. Do **not** poll-fail (Factorio ghost-spin). Shortage emits a **supply request**, not authority to seize reserved stock.

| Blocker | Response |
| --- | --- |
| Missing materials | Supply **request** |
| Awaiting haul | Haul **request** |
| Missing tools | Obtain or suspend |
| Skill | Request a qualified worker |
| Temporary obstruction | Resume when clear |
| Unprepared terrain | Request prep if that layer exists |
| Structural incompatibility | Suspend; **reassess**; no auto-retry |
| Funds | Suspend or request funds |
| Competing priorities | **Follow the meeting** |

Delegated managers may organize supporting chains **inside** assigned resources, budgets, and priorities. They may not override them.

N copies = N projects. Shortage completes **k < N** or partial instances, never a timer-fill.

## Adaptive (OPEN)

Law 0 comparison is in conversation (SE exact copy; Factorio parameters are recipes/signals **not** span; CS2 is a **player** road tool; W&R authored types scale by length).

Options: **A** exact only; **B** declared-module tiling + 01.08 on the new whole (recommended, not law); **C** autonomous engineering (not this phase).

Do not write NPC 30 m bridges as if B were ratified.
