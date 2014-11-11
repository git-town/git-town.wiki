#### NAME

git-extract - copies selected commits into their own feature branch

#### SYNOPSIS

```
git extract <branchname> [<commit>...]
git extract -abort
```

#### DESCRIPTION

Creates a feature branch and cherry-picks the commits into it.<br/>
If not given any commits, prompts the user to select commits from a list of commits unique to the current branch.

#### OPTIONS

```
<branchname>
  The name of the branch to create

<commit>
  sha to be cherry-picked into the new branch

--abort 
  aborts a previous git-extract that resulted in conflicts
```