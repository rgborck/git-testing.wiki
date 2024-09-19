Welcome to the git-testing wiki!

## Git common useful commands

```bash
git status
git pull origin master[:master] (updates the local master copy to contain origin's master code)
git push origin master:master (updates origin master to have your local master changes)
git push <your_github_fork_name> master (updates your fork on GitHub to reflect the new changes that were just pushed to origin master)
git push origin head:qa_oscarfish -f (updates QA to have the origin branch as its head)
git merge [remote]/[branch] (merges local cache of remote branch into the current local branch)
git merge --abort
git mergetool
git stash (pushes your unstaged changes so you can retrieve your changes later, perhaps run git pull to get latest and pop your stash later)
git stash list (lists your stashes)
git stash pop [stash](pushes the changes from the stash back to your working environment)
git stash apply [stash](pushes the changes from the stash back to your working environment, but leaves them on the stash)
git stash show [stash] (shows the files changed in a stash)
git stash show -v [stash] (shows the changes in the files in a stash)
git fetch [repo/remote] (updates the local cache for the remote repo)
git fetch -p (updates the local cache for the remote repo with purges, so it deletes deleted remote branches in the local cache)
git fetch [branch] (fetches the branch locally and tests to see if there will be merge conflicts, use pull after to get the files)
git log -p <filename>
git checkout <branch> (updates the working repository to have the current files of the branch requested)
git branch [branchname] [remoterepository/remotebranch] (may require a git pull afterward to be up to date)
git branch -D [branchname] (deletes a local branch)
git remote -v (displays the currently configured remote repositories)
git remote add [remote name] [remote repo url from github.com] (creates a remote tracking repository)
git checkout [remote branch] (creates a local branch tracking on the remote branch)
git checkout -b <branch name> <remote>/<branch name> (create a new branch from the remote starting point)
git branch --merged (list branches that have been merged into master)
git branch --no-merged (list branches that have not been merged into master)
git reflog (show your git branch history)
```

## Git advanced useful commands:
* cleanup your git repo regularly (i.e. monthly or when git gui asks about cleaning up).
```
git gc --aggressive
```
* show files changed in a branch compared to master
```
git diff --name-only `git merge-base origin/master HEAD`
```

* show files changed between 2 SHAs, just replace the [SHA_begin] and [SHA_end] tags:
```
git log --name-only --pretty=oneline --full-index [SHA_begin]^^..[SHA_end] | grep -vE '^[0-9a-f]{40} ' | sort | uniq
```

# Git Setup
## Generate SSH key
https://help.github.com/en/enterprise/2.16/user/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent

## Upload SSH public key to GitHub
https://help.github.com/en/enterprise/2.16/user/articles/adding-a-new-ssh-key-to-your-github-account

## Setting up a diff tool in Git

Add these settings to your .gitconfig in your specifc repo, or if you want the changes globally, find your global file.

You can find your global .gitconfig with this command:

    git config --global -e

That will open it up in your default editor. If you hate your default editor, you can change that by adding these items:

    git config --global core.editor '<Path to editor>'

Remember, <Path to editor> has to either use *nix escaped double backslashes or forward slashes. Example:

    C:/Program Files (x86)/Notepad++/notepad++.exe
    C:\\Program Files (x86)\\Notepad++\\notepad++.exe

### Using Notepad++ as the default editor on a 64 bit machine
    git config --global core.editor "'C:/Program Files (x86)/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"

### KDiff3
    [diff]
      tool = kdiff3
    [merge]
      tool = kdiff3
    [mergetool "kdiff3"]
      path = C:/Program Files/KDiff3/kdiff3.exe

### Beyond Compare
    [diff]
      tool = bc4
    [difftool "bc4"]
      cmd = \"C:/Program Files/Beyond Compare 4/bcomp.exe\" \"$LOCAL\" \"$REMOTE\"
    [merge]
    	tool = bc4
    [mergetool]
      keepBackup = false
    [mergetool "bc4"]
      cmd = \"C:/Program Files/Beyond Compare 4/BComp.exe\" \"$LOCAL\" \"$REMOTE\" \"$BASE\" \"$MERGED\"
      trustExitCode = true

## Making your difftool available in Git-Gui

The Git-Gui diff is sometimes just not sufficient because the diff algorithm used by default is not very smart. When you open Git-Gui, you may notice a Tools menu that has Add and Remove in it. To add your newly configured difftool to the Tools menu, follow these steps:

1. Click Add
2. Enter the name (i.e. Diff)
3. Enter the following command: git difftool -y $FILENAME
4. Check "Don't show the command output window"
5. Check "Run only if a diff is selected ($FILENAME not empty)"
6. Click Add

Now, when you are previewing the items in the list, you can click "Tools --> Diff" to open the file diff in your custom merge tool!
