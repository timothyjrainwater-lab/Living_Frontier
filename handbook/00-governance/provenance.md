# Provenance and migration (G)

**Date:** 2026-12-19 (Asia/Shanghai conversation time).

## What existed on Origin before this ledger

Origin `tim-rainwater/Living_Frontier` was **private** and **empty**:

- Default branch `main`
- Sole commit: `f187b269e73c51abc6a36198beeb9cafa663e04c` — *Initialize project*
- Tree SHA `4b825dc642cb6eb9a060e54bf8d69288fbee4904` — **empty tree**
- Recursive git tree: no blobs

**Nothing was lost.** There was no handbook content to migrate. Chat and Drive were never canon.

This tree is the first written handbook payload: governance, ratified Volume I slices, 32A, ODR-07 summary.

## GitHub designation

Operator selected **G**: private GitHub `timothyjrainwater-lab/Living_Frontier` is the **sole authoritative** repository.

**As of this commit, that GitHub repository does not exist** on account `timothyjrainwater-lab` (listed accessible repos did not include it; GitHub search `user:timothyjrainwater-lab Living` returned zero). This writing environment can read GitHub and can write Origin. It **cannot** create a GitHub repository (`gh` unauthenticated; GitHub tools are read-only).

Until the operator (or an agent with GitHub write) creates the **empty, private** GitHub repo and this tree is pushed there:

- This Origin copy is a **migrate payload / working copy**, not a second canon.
- After the push to GitHub succeeds, Origin is at most an optional mirror.

## Operator steps to finish G

1. On GitHub, signed in as `timothyjrainwater-lab`: **New repository** → name `Living_Frontier` → **Private** → **do not** add README, .gitignore, or license (empty repo).
2. Grant the Cursor GitHub App access to that repository (otherwise Cursor cannot see a private repo).
3. Push this tree (from any clone that has these commits):

```bash
git remote add github https://github.com/timothyjrainwater-lab/Living_Frontier.git
git push -u github main
```

4. Settings → Branches: protect `main` (require a pull request; no force-push). Bootstrap already on `main` is the exception.
5. Confirm visibility stays **Private**.
6. Optional: keep Origin as a mirror of GitHub. Do not author on Origin independently.

## Verification checklist (run after GitHub exists)

- [ ] GitHub repo private
- [ ] File list matches this tree
- [ ] Decision register present
- [ ] Open register present
- [ ] No public fork / no public visibility
- [ ] Branch protection on `main`
