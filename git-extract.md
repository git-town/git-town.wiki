#### NAME

git-extract - copies selected commits from the current branch into their own branch

#### SYNOPSIS

```
git extract <branchname> [<commit>...]
git extract -abort
```

#### DESCRIPTION

* sync the main branch
* create a feature branch off it
* cherry pick commits

If no commits are supplied, prompts the user to select from a list of commits unique to the current branch.

#### OPTIONS

```
<branchname>
  The name of the branch to create

<commit>
  sha to be cherry-picked into the new branch

--abort 
  aborts a previous git-extract that resulted in conflicts
```