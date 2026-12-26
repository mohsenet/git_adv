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



