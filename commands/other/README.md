### other git adventure


```bash
# If you add following lines in .gitignore :
#
# >>>>>    **/ = Match in any directory (recursive subdirectories).    <<<<<
# **/node_modules/                 ==> Directory
# **/node_modules  (No Trailing /) ==> Directory and Files
```

```bash
# Check if a path is ignored:
git check-ignore -v path/to/node_modules
```

#### push an existing repository from the command line
```bash
git remote add origin https://github.com/mohsenet/fastapi-next-demo.git
git branch -M main
git push -u origin main
```
For use SSH
```bash
# Change your remote URL to SSH:
git remote set-url origin git@github.com:mohsenet/fastapi-next-demo.git

# Use SSH
git push -u origin main
```

---

### Ignoring everything in a folder except `.gitkeep`
```bash
# Ignore everything in the logs directory
logs/*
# But keep the .gitkeep placeholder
!logs/.gitkeep
```

If you also have subdirectories
```bash
logs/**
!logs/.gitkeep
```

---

### Professional Git workflow(Essential commands)

nitialize a new repository, if one does not already exist:
```bash
git init
```

Inspect the current state:
```bash
git status
git diff
git log --oneline -10
```

Create a development branch:
```bash
git switch -c feature/hybrid-retrieval
```

Review the changes:
```bash
git diff --stat
git diff --check
git diff
```

Create a checkpoint after reviewing and testing:
```bash
git add -p
git commit -m "feat: implement hybrid retrieval"
```
For untracked files, review and stage them explicitly using git add <filename>.

Merge after approval:
```bash
git switch main
git merge --no-ff feature/hybrid-retrieval
```

If you work with Codex"
Do not allow it to commit secrets, automatically delete branches, force-push, or discard uncommitted changes.



