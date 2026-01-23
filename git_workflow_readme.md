# Git Workflow Notes

## Git commits to commit

Initialised the repository using:

```
git init
```

Checked status using:

```
git status
```

Updated and staged file using:

```
git add hello.sh
```

Initial commit using:

```
git commit -m "initial commit"
```

Modified file to include comments on lines 3 and 4 and made two separate commits.

First commit (partial staging):

```
git add -p
```

Selected `e` for edit mode, removed unwanted lines in the editor, saved and committed:

```
git commit -m "first change"
```

Second commit:

```
git add .
git commit -m "second change"
```

---

## History

Showed history using:

```
git log
```

Showed one-line history using:

```
git log --oneline
```

---

## Controlled entries

Show last 2 entries:

```
git log -2
```

Show commits made within the last 5 minutes:

```
git log --since="5 minutes ago"
```

Custom log format:

```
git log --pretty=format:"* %h %ad | %s (%d) [%an]" --date=short
```

---

## Check it out

Restored first, second, and latest snapshots using:

```
git checkout <commit-hash>
```

---

## Tag me

Tagged current version:

```
git tag v1
```

Tagged previous version:

```
git tag v1-beta HEAD^
```

Navigate between tags:

```
git checkout <tag>
```

List all tags:

```
git tag
```

---

## Changed your mind

Discard unstaged changes:

```
git restore <file-name>
```

Discard staged changes:

```
git restore --staged <file-name>
```

Revert last committed change:

```
git revert HEAD
```

Tag a specific commit:

```
git tag <tag-name> <commit-hash>
```

Remove commits made after v1:

```
git reset --hard v1
```

Show all commits including deleted ones:

```
git log --oneline --all
```

Delete tag to allow garbage collection:

```
git tag -d opps
```

Amend last commit (e.g., to fix author email):

```
git commit --amend
```

---

## Move it

Moved file to another directory:

```
git mv hello.sh lib/
```

---

## Blobs, trees and commits

Get latest commit hash:

```
git rev-parse HEAD
```

Show object type and contents:

```
git cat-file -t <hash>
git cat-file -p <hash>
```

Display directory tree:

```
git ls-tree <commit-hash>
```

Inspect lib directory and file contents:

```
git ls-tree HEAD:lib
git cat-file -p HEAD:lib/hello.sh
```

---

## Branching

Create and switch to new branch:

```
git checkout -b greet
```

Commit changes:

```
git add <filename>
git commit -m "commit message"
```

Switch back to main branch:

```
git checkout main
```

Compare branches:

```
git diff greet
```

View commit tree:

```
git log --oneline --graph --all
```

---

## Conflicts, merging and rebasing

Merge main into greet:

```
git checkout greet
git merge main
```

Merge with conflicts and resolve manually:

```
git checkout greet
git merge main
git add .
git commit
```

---

## Rebasing greet branch

Reset to state before merge:

```
git reset --hard <commit-hash>
```

Rebase greet on top of main:

```
git checkout greet
git rebase main
```

---

## Local and remote repositories

Clone repository:

```
git clone hello cloned_hello
```

View logs:

```
git log --oneline
```

Show remote info:

```
git remote -v
```

List all branches:

```
git branch -a
```

Fetch remote changes:

```
git fetch origin
git log --all --oneline
```

Merge remote main into local main:

```
git checkout main
git merge origin/main
```

Track remote branch locally:

```
git checkout -b greet origin/greet
```

Add remote and push branches:

```
git remote add origin <repo-url>
git checkout main
git push -u origin main
git checkout greet
git push -u origin greet
```

---

## Bare repositories

Create bare repository:

```
git init --bare hello.git
```

Add bare repo as remote:

```
git remote add origin ../hello.git
```

Pull changes from shared bare repository:

```
git remote add origin ../hello.git
git fetch origin
git checkout main
git merge origin/main
```

