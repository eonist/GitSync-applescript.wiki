- Committing

- Staging

- Merging

- Resetting. 
git reset is designed to undo local changes. 
The git reset HEAD~2 command moves the current branch backward by two commits,
- reverting. 
Generate a new commit that undoes all of the changes introduced in <commit>, then apply it to the current branch. reverting is designed to safely undo a public commit, 

- Checking out  
Checkout is a way to move back and forward in your code history.  
The git checkout command serves three distinct functions: checking out files, checking out commits, and checking out branches. In this module, we’re only concerned with the first two configurations.

- Rebasing

- Logging

- Status

- Workflows

- **Resolving conflicts**

- **Clean**

The git clean command removes untracked files from your working directory. This is really more of a convenience command, since it’s trivial to see which files are untracked with git status and remove them manually. Like an ordinary rm command, git clean is not undoable, so make sure you really want to delete the untracked files before you run it.

The git clean command is often executed in conjunction with git reset --hard. Remember that resetting only affects tracked files, so a separate command is required for cleaning up untracked ones. Combined, these two commands let you return the working directory to the exact state of a particular commit.