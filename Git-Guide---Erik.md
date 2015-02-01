**Note:** This will later be merged with Magnus Git Guide.  

#### How to create a branch
Your current branch can be seen on the first line of the output of `git status`. To create a new branch simply use the command `git branch <namn>`. You can then switch to the branch with `git checkout <namn>`. To see a list of existing branches write `git branch --list`.

#### How to see changes since last commit
This is done using the `git diff` command. If your changes are staged (see `git status`) then wont see the changes unless you instead use `git diff HEAD`.