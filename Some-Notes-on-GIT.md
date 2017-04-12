Not Finished

# GIT

## Reference

Before the notes, I recommand some tutorials and blogs to refer.
* <http://www.cnblogs.com/tugenhua0707/p/4050072.html>
* Github Help for Git: (by Github)
  * Setup : <https://help.github.com/articles/set-up-git/>
  * Tutorial and also a .. Simulator? : <https://try.github.io/>

## Frequently Used Commands & Concepts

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

* Staging Area(暂存区)

Area to group files.
When files are ready to commit, there is an area for them to be organized or grouped. Then we call it the staging area.
When a file is in this area, it is marked to be `staged`.

* `git add`

Add file to the staging area.
When a file is `untracked` or `unstaged`, you can use the command `git add <filename>` to make it `staged`.
When you want to add all modifications in the directory, use command `git add -A` and then `git status` to check which one you are not willing to add.

* `git commit`

Store the staging area.
When modifications we need have been staged, they are not in the repo yet, we can store them by this command.
That is to say, before this command, the files are still in the staging area without storing, and we can still add or remove files.
The command `git commit -m <memo>` provides us with a way for committing.
After committing, a new version is formed on your computer. And then we can push it onto the server.

* `git log`

Get a log for versions.

* `git remote add`

Create a remote repo.

* `git push`

Push a commit onto server.
After committing, changes have been recorded on your disk, but not on the server or remote repo. So we need a command to push it onto the remote repo.
`git push <remote> <branch>`
If you use `-u` switch here, the `<remote> <branch>` arguments will be stored, and when you call `git push` without arguments, the stored arguments will be default options.

* Branch(分支)

A branch is a timeline. When we create a new version and don't want it to influence 'master' branch, we can make a branch.
The default name of the original branch is 'master'. The 'master' branch should be a stable one, changes should only be on it when a version is done.

* `git branch`

Show working branch or create a branch.
Command `git branch` with no arguments will display the current branch onto screen.
Command `git branch <branch>` will create a new branch called `<branch>`.

* `git checkout`

Switch to a specific branch