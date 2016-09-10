# To setup the project:

Make sure your current version of Unity is atleast 5.4.0f3

## Steps to get the project on your machine

0. Get GitBash if you do not have it on **Windows**
1. Navigate/Create the folder that you want to hold your Unity Projects
2. Fork the GitHub Repository so you have a personal copy
3. Clone your forked repo: git clone **ht<span>tps://github.com/(your username)/team10_hgd.git**
4. Once you have it cloned, Navigate into folder that was created (should be team10_hgd): 
* git remote add (your username) **ht<span>tps://github.com/(your username)/team10_hgd.git**
* git remote set-url origin **ht<span>tps://github.com/ronaldliu/team10_hgd.git**
5. Open Unity
6. Open the folder that you cloned
- There you go you should have everything setup
- Unity might have to create somethings

##Development Workflow

1. Find task to do
2. Create an issue for the task (Title, Short Description, Assign it to yourself)
3. Make sure you are on master on your machine. (git checkout master)
4. Make sure master is up to date. (git fetch origin -> git merge origin/master)
5. Create a branch for your issue. (git checkout -b (name of issue))
6. Do work...
7. When done...
8. git add -A
9. git commit -m "(insert message here)"
10. git push (name of your remote) (name of branch)
11. Go into GitHub -> Pull-Request -> Create a Pull-Request **OR** Do it from the branch menu **OR** in the code section at the top


IMPORTANT: Try to make sure that 2 people are not working on the same thing at the same time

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
 -Helpful link to viewing tasks: https://docs.google.com/a/mtu.edu/document/d/1DmAXAfw8Nk63EE5v9TiVeZPFAVkVcZqGPAvZAaGuNXM/edit?usp=sharing

**++<<<<<<< 5da6a18822cf2731d879ac63470317a59b96e930** (This is what your head is at)

 +Helpful link to viewing tasks: https://docs.google.com/a/mtu.edu/document/d/1DmAXAfw8Nk63EE5v9TiVeZPFAVkVcZqGPAvZAaGuNXM/edit?usp=sharing
 +
 +A test...
- Another another one...
++Another another one...

**++=======** (Divider)

++Helpful link to viewing tasks: https://docs.google.com/a/mtu.edu/document/d/1DmAXAfw8Nk63EE5v9TiVeZPFAVkVcZqGPAvZAaGuNXM/edit?usp=sharing

**++>>>>>>> And another one** (Your current branch changes are above this ^^^^)

8. Go into the file(s) and resolve conflicts. **YOU MAY NEED TO CONTACT WHOEVER ELSE TO RESOLVE THE CONFLICT**
9. All conflicts resolved.  The code should not have anymore of Git's "garbage".
10. **git add -A** (add your changes)
11. **git rebase --continue** (finish the rebase)
12. **git push (your remote) (your branch) -f** (force updating of your branch because rebasing is changing history and git doesn't like that)
13. There you go.  I hope everything still works.
