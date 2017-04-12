# GIT

## Reference

Before the notes, I recommand some tutorials and blogs to refer.
* <http://www.cnblogs.com/tugenhua0707/p/4050072.html>
* Github Help for Git: (by Github)
  * Setup : <https://help.github.com/articles/set-up-git/>
  * Tutorial and also a .. Simulator? : <https://try.github.io/>

## Frequently Used Commands & Concepts

### Basic

* Repo(版本库)

Repo, short for repository, can be abstracted to a directory, under which all changes will be monitered by git to be recalled or reset.

* `git init`

Initialize a repo. When a directory, called workspace, is built, init it to make it a repo. Then a new hidden directory named `.git` will appear beneath the directory. You should not change anything in the directory `.git` for it is part of repo not workspace.

* `git status`

Check for status of the repo.
Everything changed in the repo will be filtered to display.
`untracked`: When a file is marked 'untracked', usually it is a new file.

*   `git config`

Configure git.
Some settings to configure git. Used when setting up.

### Staging

* Staging Area(暂存区)

Area to group files.
When files are ready to commit, there is an area for them to be organized or grouped. Then we call it the staging area.
When a file is in this area, it is marked to be `staged`.

* `git add`

Add file to the staging area.
When a file is `untracked` or `unstaged`, you can use the command `git add <filename>` to make it `staged`.
When you want to add all modifications in the directory, use command `git add -A` and then `git status` to check which one you are not willing to add.

* `git checkout --`

Unstage file.
When a file is staged, you can run `git checkout -- <filename>` to reset it. Then the file will be set from `staged` to `unstaged`.

* `git reset`

* Deleted files

Files deleted in the directory are marked `deleted`.  Deletion will be committed on committing.
Additionally, `git add -A` will also include deleted files.

### Committing & Resetting

* `git commit`

Store the staging area.
When modifications we need have been staged, they are not in the repo yet, we can store them by this command.
That is to say, before this command, the files are still in the staging area without storing, and we can still add or remove files.
The command `git commit -m <memo>` provides us with a way for committing.
After committing, a new version is formed on your computer. And then we can push it onto the server.

* `git log`

Get a log for all versions.
Version ifdentifier, author and time will be shown.

* Version identifier & HEAD

Every commission will be with symbol composing of 40 hex number, the last seven of which is used to refer to a commission.
`HEAD` points to the last version, and `HEAD^` the last but one, `HEAD^^` the last but two, etc., and `HEAD~10` for ten.

* `git reset --hard`

Revert the version to the specific one.

### Remote Operation

* `git remote add`

Create a remote repo.

* `git push`

Push a commit onto server.
After committing, changes have been recorded on your disk, but not on the server or remote repo. So we need a command to push it onto the remote repo.
`git push <remote> <branch>`
If you use `-u` switch here, the `<remote> <branch>` arguments will be stored, and when you call `git push` without arguments, the stored arguments will be default options.

* `git pull`

Pull latest version.

### Branch

* Branch(分支)

A branch is a timeline. When we create a new version and don't want it to influence 'master' branch, we can make a branch.
The default name of the original branch is 'master'. The 'master' branch should be a stable one, changes should only be on it when a version is done.

* `git branch`

Show working branch or create a branch.
Command `git branch` with no arguments will display the current branch onto screen.
Command `git branch <branch>` will create a new branch called `<branch>`.

* `git checkout`

Switch to a specific branch
`git checkout <branch>`.
`git checkout -b <branch>` will create the branch `<branch>` and then switch to it.
Remember `git checkout -- <filename>`? If you omit the option `--`, and you have a branch called exactly `<filename>`, the command will switch to the branch instead.

* `git merge`

Merge a branch to current branch.
`git merge <branch>`

* Conflict

When a version has conflict with another, it will be automatically merged if there are only insertions & deletions. But if two different mod...ns have been made, the auto merge will fail. And conflicted will be displayed like
```
<<<<<<< HEAD
<content in HEAD>
=======
<content in branch>
>>>>>>> <branch_name>
```
Then you should modify the file manually and add and commit.

### Stashing

* `git stash`

Stash a branch.
When you pull or create a new branch, you may want to hide all your mod...ns. Stash it.
After calling `git stash`, your work will be hidden and the branch behave as you didn't done that.

* `git stash list`

List out stashes.

* `git stash apply`/`git stash pop`

Recover into a stash.
The `apply` version will not delete the stash, but the latter will.
You can also run `git stash drop` to delete a stash manually.

### Other

* `git diff`

View the difference of specific file before and after a version, or the difference between two versions.