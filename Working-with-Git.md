Let's walk through the example of you wanting to contribute a feature to CARLsim, say support for short-term plasticity (STP). (However, pretty much the same would apply to creating a research branch "proj/" or a bugfix branch "bug/".

### Step 1: Git 101
Git is a little different from SVN. There's a bunch of good tutorials out there. However, the easiest introduction is probably this one: http://rogerdudler.github.io/git-guide/.
There's a local and a remote repository. The local exists only on your machine, the remote is what you see on GitHub. So when you `commit` something, it will only be committed to your local repo. If you want others to see your changes, you have to `push` them to the remote repo.

After installation (see [[Home]]), navigate to your CARLsim folder. Run `git branch` from the command line. This will show a list of all CARLsim branches that are currently in your local repo. You should at least see branches "master" and "develop". The branch you're on is marked with an asterisk.
Now run `git branch -a`. This will show all remote branches, too.

### Step 2: Make sure you have the latest code base
Run `git fetch --all` to fetch all remote changes that are not yet present in your local repo. Now switch to the branch "develop" by running `git checkout develop`. In case the remote repository has changed, you should now see a message that says "Your local branch is behind ... and can be fast-forwarded". To fast-forward (include the latest remote changes in your local repo), run `git pull origin develop`. Note: You can run `git pull` at any time, worst case is a message "Already up-to-date".

Technically, Git should keep track of all remote changes. However, we did have some difficulty with that (may depend on the Git version you have)... To avoid this, run `git branch --set-upstream develop remotes/origin/develop`. Repeat for all other branches. This will make sure that Git is always aware of remote changes.

### Step 3: Inform the team you're tackling a certain feature
Go to the [Issues](https://github.com/UCI-CARL/CARLsim/issues) page and make sure the feature to be implemented has its own entry in the Issues list. Assign yourself to the issue (so that others will now you'll take care of it and won't start working on it, too).

### Step 4: Create your own branch to start coding
By now, you should have read our [[Branching]] guide, and know that a suitable branch name for an STP implementation would be "feat/STP". From the Do's and Don'ts you should know that you must not work on "develop", but instead create your own branches.
First, run `git branch` again to verify you're on the "develop" branch. Now run `git checkout -b feat/STP`. This will create branch "feat/STP" based on the latest status of "develop" (the branch which we are currently on). Run `git branch` again: The asterisk should now be next to "feat/STP".
Push the branch to the remote repo by running `git push origin feat/STP`.
Now that both local and remote branches exist, run `git branch --set-upstream feat/STP remotes/origin/feat/STP` to keep the local and remote branches synced up.

### Step 5: Check the status of your local changes
Now that you're on branch "feat/STP", you can start coding. Git will automatically keep track of your local changes. You can check which files have been changed since the last commit by using `git status`.
If you have compiled and run CARLsim, there should be a bunch of files (such as .o, .log, .txt, etc.) under "Untracked files". These are metafiles created by CARLsim, and we do not include them in the repo (see next step).
You can see a list of all files in the local repo by using `git ls-files`.
Also helpful (but not git-related) is the command `tree` (shows you the current directory tree).

### Step 6: Commit changes
Once you made some changes to your branch, you wanna save these changes by committing them to the local repo. For this, run `git commit -am "my message"`, where the string "my message" should be a brief, informative message about what changes you made. "Fixed some bugs" or "Made some changes" is not very helpful here...consider instead a list of brief statements: "added flag sim_with_STP; implemented interface calls for setSTP", etc.
The option `-a` will make sure that Git will only commit files it is already tracking. This ensures that we don't commit metafiles such as .o, .log, .txt, etc. In case you added/created another file, it will show up under "Untracked files" when you run `git status`. To stage them for a commit, you need to run `git add new_file.cpp` for every new file that you add. However, you need to do that only once; from then one, Git will know about them and commit them automatically.
Consider committing often, after each "mini-step" towards the goal. This will help you reset to some previous stage in case something goes wrong, and it will help us in hindsight make sense of what changes were made in the code and when.

### Step 7: Push local changes to the remote repo
After using `git commit` changes will be saved, but only locally. To make them available to others (and make them show up on GitHub), you have to push them to the remote repo. For this, simply run `git push origin feat/STP`, where "origin" is the default name for the remote repo, and "feat/STP" is the branch we're currently working on.

### Step 8: Repeat Steps 6 and 7 until you're done
In case more than one person are working on "feat/STP", it is a good idea to `git pull` before you start working on "feat/STP" again. If you're the only one working on the branch, there's no need for that.

### Step 9: Open a pull request
Afer you're done implementing, documenting, and testing your new feature, we're ready to add your changes to the "develop" branch. For this, you need to create a pull request, which will inform the team about the upcoming changes and gives them a chance to look through your code before continuing.
To create a pull request, go to the CARLsim repo on GitHub and change to the "Pull requests" section (icon on the right-hand side). Then on top, from the drop-down list choose "develop" as the base branch, and "feat/STP" as the compare branch.
Then click on "Create pull request". This will lead GitHub to decide whether the two branches can be merged automatically, or whether the merging has to be done manually.
Now, enter a complete description of the new functionality in the text box. This information will be sent around to the team per e-mail, and will also remain in the list of closed Issues. Make sure to include a list of changes you made, and explain to the team on how to use the new functionality. Take some time to do this, as we will be required to release documentation anyway. So it's faster to make that good in the first run.
When you're done, click on "Send pull request" and you're done.


***
***

Additional steps may be helpful along the way.

### Step A.1: Merging the latest status of develop into your feature branch
Let's say you've been working on your "feat/STP" branch for quite a while, and now the code base in "develop" has changed. You don't have to, but it would be a good idea to merge the latest version of develop back into your branch.
For this, if you haven't already, switch to your feature branch by running `git checkout feat/STP`. Now run `git merge develop`. This will merge the latest "develop" in the branch you're currently on ("feat/STP").
If the two branches haven't diverged too much, this should be done automatically.

### Step A.2: Manual merging / Resolving merge conflicts
In case the merge from above cannot be done automatically, you need to run the mergetool yourself. In this case, git will tell you that.
For example `meld` is a good merge tool. If you don't have it installed already, run `sudo apt-get install meld`.
Then run `git mergetool` (this should automatically select meld, else `Ctrl+C` and run `git mergetool meld`).
For each file where there's a conflict, you need to hit `Enter` and meld will open with three windows. The left window will contain the *local* file (what was in "feat/STP"), whereas the right window will contain the *remote* file (what was in "develop"). The center window is what will be saved. So you need to click on the arrows for each conflicting code segment, to generate a coherent version in the center window that will be saved. Click into the center window, save, and exit meld.
Repeat the process for all conflicting files.
Once you're done, you can commit the local changes using `git commit -am "manual merge of develop into feat/STP"`.

### Step A.3: Switching branches with uncommitted changes
Git will not allow you to switch branches if you have currently uncommitted changes in "feat/STP". But say you've been working on "feat/STP" and not ready for a commit, but you need to temporarily switch to another branch. You can temporarily save all local changes to "feat/STP" by running `git stash`. Now if you run `git checkout develop`, Git will actually allow you to do that.
Later on, you can switch back to "feat/STP" by running `git checkout feat/STP`, and get all your temporarily saved changes back by running `git stash pop`. Very helpful tool!

### Step A.4: Cleaning your local directory
If you switch branches, local but untracked files will remain the directory. You can run `git clean -fd` to get rid of them.