[[Home]]

# Git Cheatsheet

This page keeps the original commands but groups them by intent so they are easier to scan during daily work.

## Setup and inspection

Set the Git credential helper on Windows so the first authenticated push can store the token:

```sh
$> git config --global credential.helper manager-core\
```

List local and remote branches, refresh remote refs, and remove deleted remote references:

```sh
$> git branch -v -a || git fetch
$> git fetch --all --prune
```

List branches with author information:

```sh
$> git for-each-ref --format='%(if)%(authorname)%(then)%(authorname)%(end): %(refname)' --sort=authorname
```

Inspect repository configuration:

```sh
$> git config --get remote.origin.url
$> git config --global -e
```

Create a short alias:

```sh
$> git config --global alias.st "status"
```

## Branching

Switch branches:

```sh
$> git checkout brancheName
```

Create a local branch from a remote branch:

```sh
$> git checkout -b branch-name origin/branch-name
```

Show local branches:

```sh
$> git branch
```

Delete a local branch:

```sh
$> git branch --delete <branchname>
```

Delete local branches with force (the note in the original file implies using this to remove extra branches):

```sh
$> git branch -D git branch
```

Remove local references for branches that no longer exist on remote:

```sh
$> git fetch -p (prune)
```

List local branches whose upstream branch is gone:

```sh
$> git fetch -p && for branch in $(git for-each-ref --format '%(refname) %(upstream:track)' refs/heads | awk '$2 == "[gone]" {sub("refs/heads/", "", $1); print $1}'); do echo $branch; done
```

To actually delete them, replace `echo $branch` with `git branch -D $branch`.

## History and diffs

Show full patch history:

```sh
$> git log -p
```

Pretty graph view:

```sh
$> git log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
```

Compare branch names only:

```sh
$> git diff --name-only branch1 branch2
```

Show diff statistics between two commits or branches:

```sh
$> git diff --stat hash1/branch1 hash2/branch2
```

Show staged Java files only:

```sh
$> git diff --cached --diff-filter=ACMR --name-only -- "*.java"
```

Show the commits that differ between two branches in a compact line format:

```sh
$> git log branc1..branch2 --pretty=format:"%h%x09%an%x09%ad%x09%s"
```

Reference note kept from the original sheet:

`....` Git branch link

## Sync with remote

Push changes:

```sh
$> git push
$> git push origin/master
```

Pull changes:

```sh
$> git pull
$> git pull --rebase
```

Refresh the branch from upstream and discard local changes:

```sh
$> git fetch --all
$> git pull --no-commit
$> git reset --hard '@{u}'
```

## Commit and staging

Create a commit:

```sh
$> git commit -m "commity msg"
```

Unstage a directory:

```sh
$> git reset HEAD <directoryName>
```

Unstage a file or directory while keeping the working copy changes:

```sh
$> git reset HEAD -- <file or directory>
$> git restore --staged <file or directory>
```

Reset a specific file:

```sh
$> git checkout -- <archivo>
```

Reset one file back to `HEAD`:

```sh
$> git checkout HEAD -- my-file
```

## Reset and force operations

Abort a merge or force-reset the branch:

```sh
$> git merge --abort
git reset --hard
```

Reset to a commit and force-push the branch:

```sh
$> git reset --hart 'commit hash'
$> git push --force origin 'branch name'
```

These commands are intentionally destructive. Use them only when you are sure rewriting history is acceptable.

## Merge and rebase conflict flow

Merge `feature` into `master` and resolve conflicts from the CLI:

```sh
$> git checkout master
$> git merge feature
```

If there is a conflict:

To select the changes done in `master`:

```sh
$> git checkout --ours {file_name or .(all)}
```

To select the changes done in `feature`:

```sh
$> git checkout --theirs {file_name or .(all)}
```

Then stage and continue:

```sh
$> git add {file_name or .(all)}
$> git merge --continue
```

Rebase `feature` on top of `master` and resolve conflicts:

```sh
$> git checkout feature
$> git rebase master
```

If there is a conflict:

To select the changes done in `master`:

```sh
$> git checkout --ours {file_name or .(all)}
```

To select the changes done in `feature`:

```sh
$> git checkout --theirs {file_name or .(all)}
```

Then stage and continue:

```sh
$> git add {file_name or .(all)}
$> git rebase --continue
```

Rebase-squash the last `X` commits:

```sh
$> git rebase -i HEAD~X
```

In the editor, change `pick` to `squash` for the commits that should be combined.

Merge-squash another branch into the current one:

```sh
$> git merge --squash [branch/name]
```

Rebase the current feature branch onto another base branch:

```sh
$> git checkout feature/branch
$> git rebase --onto develop feature/branch
```

## Stash

Create a named stash, including untracked files:

```sh
$> git stash save -u name_relevante_for_identification
```

List stashes:

```sh
$> git stash list
```

Apply and remove the latest stash (or a specific stash):

```sh
$> git stash pop
$>git stash pop stash@{n}
```

Apply a stash but keep it in the stash list:

```sh
$> git stash apply
$>git stash apply stash@{n}
```

Inspect the content of a stash:

```sh
$> git stash show stash@{N}
$>git stash show -p stash@{N}
```

## New repository flow

Push code to a new remote repository:

```sh
$> git init
$> git add .
$> git commit -m ""
$> git remote add origin <URL.git>
$> git branch --set-upstream-to=origin/<branch> <branch>
$> git pull --rebase
$> git push
```
