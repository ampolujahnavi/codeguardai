# CodeGuard AI - Git Collaboration Workflow

## Main Working Branch
feature/backend

## Before Starting Work
1. Open the project folder.
2. Check the current branch using git branch.
3. Switch to feature/backend if needed.
4. Pull the latest changes.

```powershell
git switch feature/backend
git pull origin feature/backend
```

## After Making Changes
1. Check changed files.
2. Add only your assigned files.
3. Commit with a meaningful message.
4. Push to the shared branch.

```powershell
git status
git add path/to/your/file
git commit -m "Describe your changes"
git push origin feature/backend
```

## Collaboration Rules
- Coordinate before editing shared files.
- Pull the latest changes before starting work.
- Do not overwrite another member changes.
- Commit small, meaningful changes.
- Do not push .env files, passwords, or API keys.
- Do not use git push --force.
- Inform the team before changing common interfaces.
- If a push is rejected, do not force push; ask the team lead for help.

## Important
All members currently work on feature/backend.
Only edit your assigned module unless the team coordinates a shared change.
If multiple members change the same file, coordinate before committing.
