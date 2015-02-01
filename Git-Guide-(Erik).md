**Note:** This will later be merged with Magnus Git Guide.  

## Viewing Changes
Viewing changes (also known as **diffs**) are done with the `git diff` command.

#### Since last commit
The command for this is simply `git diff`. If some of your changes are staged (see `git status`) then you have to use the command `git diff HEAD` to see them.

#### Between two branches
If your changes are staged (see `git status`) then wont see the changes unless you instead use `git diff HEAD`.

## Stashing Changes
Sometimes you want to stash away your changes temporarily without making a commit, such as when you want to do a `git pull` to get someone else's code you need to complete your commit. This can be done by executing `git stash`, saving your changes to the stash, followed by what you want to do (such as `git pull`) and finally `git stash pop` to get your changes back. Conflicts may arise if git fails to auto-merge, these conflicts are resolved in the same way as normal merge-conflicts.

## Branches

#### How to create a branch
Your current branch can be seen on the first line of the output of `git status`. To create a new branch simply use the command `git branch <namn>`. You can then switch to the branch with `git checkout <namn>`. To see a list of existing branches write `git branch --list`.

#### How to merge two branches
Merge the changes in another branch into the current branch with `git merge <branch>`.
For example if the current branch is `master` and you want to merge the changes from branch `topic` into master then simply write `git merge topic`.

**Before**

            A---B---C topic 
           /                
      D---E---F---G master  

**After**

           A---B---C topic      
          /         \           
     D---E---F---G---H master   


## External Resources
 - [Learn Git Branching](https://pcottle.github.io/learnGitBranching/), highly recommended!