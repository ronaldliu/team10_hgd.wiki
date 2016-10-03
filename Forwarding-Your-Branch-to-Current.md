##Fast forwarding a branch
###This section is to teach you how to fast-forward your current branch to match master
####Fast forwarding a branch is easy.  Its pretty much the same thing as solving merge conflicts.

1. Make sure you are in the branch you want to forward.  If not (**git checkout "name of branch"**)
2. Now get the most recent version of the repo from git. (**git fetch origin**)
3. Now do assuming there are no conflicts you should be able to just do a **git rebase origin/master**
4. You should be good then!