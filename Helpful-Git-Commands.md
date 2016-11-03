### List your list of remotes
git remote -v
### List the branches you have currently
git branch
### Check what changes are within your current branch
git status
### A history of your commits
git log
### Unstage a commit ("reverts" a commit so that you can unstage certain files that you do not want)
git reset --soft HEAD^
### Uncheck all files for committing *useful for resetting your branch to head
git checkout .
### Reset your branch to HEAD
git reset --hard