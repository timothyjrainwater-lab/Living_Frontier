# Architecture G — one source of truth

**Status:** Operator-ratified 2026-12-19.  
**Doctrine:** One voice, one rule, one source of truth.

GitHub `timothyjrainwater-lab/Living_Frontier` is the sole handbook. Both agents have persistent access without the operator’s computer remaining online.

| Component | Responsibility |
| --- | --- |
| GitHub `timothyjrainwater-lab/Living_Frontier` | **Sole authoritative handbook** |
| Cursor | Primary research and authorship environment |
| Aegis | Independent review, reconciliation, and validation |
| Origin | Optional synchronized **mirror**. Never a second handbook |
| Local clones | Working copies only |
| Pull requests | Traceable proposed amendments |
| Operator | Final authority over foundational decisions |

## Branch policy

- Protect `main`.
- Handbook changes land through **reviewable pull requests**.
- Direct push to `main` is a bootstrap exception, not a habit.

## What is not canon

Chat transcripts, Google Drive copies, desktop folders, and Origin working trees are **not** the handbook. They become canon only when saved here (on GitHub, once that remote exists) and accepted.

## Visibility

Operator override 2026-12-19: the GitHub handbook is **public** so GitHub Free can protect `main`. Origin may remain private. This is not a license to publish game code or assets; there is no game code in this phase.

**Do not commit** credentials, 2FA recovery material, personal identity files, or unrelated continuity records to this public repository. Chat and Drive are evidence, not a second handbook.
