# Architecture G — one source of truth

**Status:** Operator-ratified 2026-12-19.  
**Doctrine:** One voice, one rule, one source of truth.

A private GitHub repository gives both agents persistent, independent access without requiring the operator’s computer to remain online.

| Component | Responsibility |
| --- | --- |
| Private GitHub `timothyjrainwater-lab/Living_Frontier` | **Sole authoritative handbook** |
| Cursor | Primary research and authorship environment |
| Aegis | Independent review, reconciliation, and validation |
| Origin | Optional synchronized **mirror**. Never a second handbook |
| Local clones | Working copies only |
| Pull requests | Traceable proposed amendments |
| Operator | Final authority over foundational decisions |

## Branch policy (intended)

- Protect `main`.
- After the bootstrap commit, handbook changes land through **reviewable pull requests**.
- Direct push to `main` is a bootstrap exception, not a habit.

## What is not canon

Chat transcripts, Google Drive copies, desktop folders, and Origin working trees are **not** the handbook. They become canon only when saved here (on GitHub, once that remote exists) and accepted.

## Privacy

Keep the GitHub repository **private** throughout. Do not make it public as a convenience for agents.
