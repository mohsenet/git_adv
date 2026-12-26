# My Git adventures

- [add public key](https://github.com/mohsenet/my_git_adventures/tree/main/commands/add_public_key)
- [push methods](https://github.com/mohsenet/my_git_adventures/tree/main/commands/push_methods)
- [Global & Special](https://github.com/mohsenet/my_git_adventures/tree/main/commands/global_and_special)
- [git rm](https://github.com/mohsenet/my_git_adventures/tree/main/commands/git_rm)
- [rename branch](https://github.com/mohsenet/my_git_adventures/tree/main/commands/rename_branch)
- [use ssh over https port](https://github.com/mohsenet/my_git_adventures/tree/main/commands/use_ssh_over_https_port)
- [detect remote git repository](https://github.com/mohsenet/my_git_adventures/tree/main/commands/detect_remote_git_repository)
- [passphrase for the SSH key](https://github.com/mohsenet/my_git_adventures/tree/main/commands/passphrase_for_the_SSH_key)
- [install git](https://github.com/mohsenet/my_git_adventures/tree/main/commands/install_git)
- [combine commits](https://github.com/mohsenet/my_git_adventures/tree/main/commands/combine_commits)
- [commit](https://github.com/mohsenet/my_git_adventures/tree/main/commands/commit)
- [Create Branch](https://github.com/mohsenet/my_git_adventures/tree/main/commands/create_branch)
- [Other](https://github.com/mohsenet/my_git_adventures/tree/main/commands/other)
- [local changed remote changed](https://github.com/mohsenet/my_git_adventures/tree/main/commands/local_changed_remote_changed)
- [when 22 port block](https://github.com/mohsenet/my_git_adventures/tree/main/commands/when_22_port_block)


---

## Professional Git workflow(Essential commands)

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
