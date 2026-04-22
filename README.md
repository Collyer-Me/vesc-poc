# VescPOC

Starter repository with a simple, safe collaboration workflow for two developers.

## Branching strategy

- `main` is protected and always deployable.
- Never commit directly to `main`.
- Create short-lived branches from `main`:
  - `feature/<name>-<short-task>`
  - `fix/<name>-<short-task>`
  - `chore/<name>-<short-task>`

## Pull request flow

1. Sync `main` locally.
2. Create your branch from `main`.
3. Commit and push your branch.
4. Open a PR into `main`.
5. PR requires review before merge.
6. Use squash merge and delete branch after merge.

## Quick start commands

```bash
git checkout main
git pull
git checkout -b feature/yourname-short-task
# make changes
git add .
git commit -m "Add: short description"
git push -u origin feature/yourname-short-task
```
