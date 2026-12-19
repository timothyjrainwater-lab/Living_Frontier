# Provenance and migration (G)

**Date:** 2026-12-19 (Asia/Shanghai conversation time).

## What existed on Origin before this ledger

Origin `tim-rainwater/Living_Frontier` was **private** and **empty**:

- Default branch `main`
- Sole commit: `f187b269e73c51abc6a36198beeb9cafa663e04c` — *Initialize project*
- Tree SHA `4b825dc642cb6eb9a060e54bf8d69288fbee4904` — **empty tree**
- Recursive git tree: no blobs

**Nothing was lost.** There was no handbook content to migrate. Chat and Drive were never canon.

The first written handbook payload is commit `f77fc9f772b97bd6de1142eddadd2fefd625d1dd` (tree `3369c4edb1c394b068176c7e64411de0353ca9ad`): governance, ratified Volume I slices, 32A, ODR-07 summary. **26 files.**

## GitHub is now the authority

Operator selected **G**. Operator created empty private GitHub `timothyjrainwater-lab/Living_Frontier` (no README, no license). Cursor GitHub App: all repositories.

That same commit was pushed to GitHub `main` at 2026-12-19 12:52 Asia/Shanghai.

| Check | Result |
| --- | --- |
| Visibility | **Private** |
| Tip commit | `f77fc9f772b97bd6de1142eddadd2fefd625d1dd` (matches Origin) |
| Tree | `3369c4edb1c394b068176c7e64411de0353ca9ad` (matches Origin) |
| File count | 26 blobs |
| Decision register | present |
| Open register | present |
| Public fork | none |
| Branch protection on `main` | **not set yet** |

Origin is an optional **mirror**. Do not author a second handbook there.

## Remaining operator step

Settings → Branches: protect `main` (require a pull request; no force-push). Bootstrap already on `main` is the exception.
