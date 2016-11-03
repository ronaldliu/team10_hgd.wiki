### List your list of remotes
git remote -v
### List the branches you have currently
git branch
### Check what changes are within your current branch
git status
### A history of your commits
git log
### Unstage changes to files since HEAD
- **reverts a commit softly (keeps your changes) so that you can unstage certain files that you do not want**

git reset --soft HEAD^
### Reset your branch to HEAD (a meaner version of git reset --soft)
git reset --hard (does not keep your changes)
### Uncheck **all** files for committing *useful for resetting your branch to head
git checkout .
### Uncheck **some** files for committing *you have a file that you don't want to commit
git checkout '_path to file(s)_'