### Commands

- [git-extract](/Originate/git-town/wiki/git-extract)
- [git-hack](/Originate/git-town/wiki/git-hack)
- [git-prune-branches](/Originate/git-town/wiki/git-prune-branches)
- [git-ship](/Originate/git-town/wiki/git-ship)
- [git-sync](/Originate/git-town/wiki/git-sync)
- [git-sync-fork](/Originate/git-town/wiki/git-sync-fork)

### Output

Each command is simply running a series of git commands. Every git command is printed in the following format:

```
[<branchname>] git <command>
<output>
```

### Notes

* each command only fetches the remote repository once
* automatically prunes no longer existing remote branches
* only pushes to the remote when the local branch is ahead