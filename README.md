# Living Frontier — Foundational Handbook

Private design ledger for **Living Frontier**: a persistent, procedurally generated world whose gameplay is supposed to emerge from shared physical, character, economic, and construction laws — not from a pile of disconnected minigames.

This repository is the **single authoritative handbook**. Chat is not canon. Drive copies are not canon. Desktop clones are working copies only.

| Role | Responsibility |
| --- | --- |
| **Private GitHub `timothyjrainwater-lab/Living_Frontier`** | Sole authoritative handbook (designated; see bootstrap below) |
| Cursor | Primary research and authorship |
| Aegis | Independent review, reconciliation, validation |
| Origin | Optional mirror — never a second handbook |
| Local clones | Working copies |
| Pull requests | Traceable proposed amendments |
| Operator | Final authority on foundational decisions |

**Status:** Pre-implementation. **No game code is authorized.** Writing, research, and validation only.

## Architecture (operator, 2026-12-19)

See [`handbook/00-governance/architecture-G.md`](handbook/00-governance/architecture-G.md).

- **G:** Private GitHub `timothyjrainwater-lab/Living_Frontier` is designated the **sole** source of truth.
- Keep that repository **private**.
- Protect `main`. Land handbook changes through reviewable pull requests after bootstrap.
- Origin may **mirror**. Do not maintain two handbooks.

**Bootstrap status:** GitHub `Living_Frontier` has **not** been created yet from this environment (no GitHub write token here). Origin was verified **empty** (initialize commit, empty tree) — nothing to lose. This tree is the migrate payload. Finish G with the steps in [`handbook/00-governance/provenance.md`](handbook/00-governance/provenance.md).

## How to read this ledger

1. [`CONTRIBUTING.md`](CONTRIBUTING.md) — Law 0 / 0.1, PRs, what may not be invented.
2. [`handbook/00-governance/decision-register.md`](handbook/00-governance/decision-register.md) — ratified law.
3. [`handbook/00-governance/open-register.md`](handbook/00-governance/open-register.md) — OPEN items (do not fill silently).
4. [`handbook/00-governance/volume-map.md`](handbook/00-governance/volume-map.md) — twelve volumes as **index**.
5. Volume files under `handbook/` — third-pass (or second-pass) specs.

Listing a chapter in the 12-volume map does **not** ratify a mechanic inside it.

## Run locally

This is markdown. Clone, read, edit on a branch, open a PR.

Once GitHub exists (private):

```bash
git clone https://github.com/timothyjrainwater-lab/Living_Frontier.git
```
