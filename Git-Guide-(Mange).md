# Undoing commits

The two most common types of undoing commits in git are by using the commands reset and revert. 
git reset will move a branch backwards in time, with the behavior of the commit never happened in the first place. But it only works locally.

Before:

    C1
    |
    C2 master

After:

    C1 master
     |
    (C2)

`git reset HEAD~1` or `git reset HEAD^` will move the selected branch backwards one commit.
`git reset` works wonders when working with local branches, but it doesn’t work for remote branches being used by others.

To be able to reverse changes and share them we use `git revert`. 
`git revert HEAD` reverts the code of the branch one step and then commits the reversed change, meaning it commits a version of the old changes on the existing branch.

Before:

     C1
      |
     C2 master

After:

     C1 
      |
     C2
      |
     C2' master (same as C1)

Note that in this example `HEAD` is attached to `master`. If `HEAD` is attached to another branch it will commit on that branch.