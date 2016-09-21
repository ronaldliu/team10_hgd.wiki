##Handling Merge conflicts
1. So your pull-request has a merge conflict
2. Navigate to the branch your merge conflict
3. **git fetch origin** (Get the most recent changes from the repo)
4. **git rebase origin/master**
5. Now your console should look something like this: 
**MTU+ronaldl@Fallout MINGW64 ~/Unity_Proj/team10_hgd (anotha_test|REBASE 1/1)** This means conflict
6. Now you need to resolve the conflicts! Wooo!
7. To check what needs to be changed, a helpful command is **git diff**

$ git diff

**++<<<<<<< 5da6a18822cf2731d879ac63470317a59b96e930** (This is what your head is at)

 ++ A conflict

 ++ Changes in master

**++======= (Divider)**

 ++ A conflict

**++>>>>>>> And another one** (Your current branch changes are above this ^^^^)

8. Go into the file(s) and resolve conflicts. **YOU MAY NEED TO CONTACT WHOEVER ELSE TO RESOLVE THE CONFLICT**
9. All conflicts resolved.  The code should not have anymore of Git's "garbage".
10. **git add -A** (add your changes)
11. **git rebase --continue** (finish the rebase)
12. **git push (your remote) (your branch) -f** (force updating of your branch because rebasing is changing history and git doesn't like that)
13. There you go.  I hope everything still works.##Handling Merge conflicts
1. So your pull-request has a merge conflict
2. Navigate to the branch your merge conflict
3. **git fetch origin** (Get the most recent changes from the repo)
4. **git rebase origin/master**
5. Now your console should look something like this: 
**MTU+ronaldl@Fallout MINGW64 ~/Unity_Proj/team10_hgd (anotha_test|REBASE 1/1)** This means conflict
6. Now you need to resolve the conflicts! Wooo!
7. To check what needs to be changed, a helpful command is **git diff**

$ git diff

**++<<<<<<< 5da6a18822cf2731d879ac63470317a59b96e930** (This is what your head is at)

 ++ A conflict

 ++ Changes in master

**++======= (Divider)**

 ++ A conflict

**++>>>>>>> And another one** (Your current branch changes are above this ^^^^)

8. Go into the file(s) and resolve conflicts. **YOU MAY NEED TO CONTACT WHOEVER ELSE TO RESOLVE THE CONFLICT**
9. All conflicts resolved.  The code should not have anymore of Git's "garbage".
10. **git add -A** (add your changes)
11. **git rebase --continue** (finish the rebase)
12. **git push (your remote) (your branch) -f** (force updating of your branch because rebasing is changing history and git doesn't like that)
13. There you go.  I hope everything still works.