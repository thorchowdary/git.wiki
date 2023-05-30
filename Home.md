# git lifecycle:

working ares(untracked)------tracked area---stagging----local repo----remote(GitHub)


commands in git:
----------------
* git clone "url"
* git checkout -b branchName --> to create the branch 
* git checkout branch --> to switch the branch
* git branch -M main --> to modify the branch name to main
* git branch -d branchName --> to delete the branch.
* git add . -> It will add all the files into the staging area(tracked)
* git add index.html -->to add specific files in the staging area
* git commit -m "message" --> to specify the commit message
* `git commit -m '`
  *  `code is fixed`
  *   `junits are done'` --> for multiline commit message
* git branch --> to know the branch named
* git log -->to see all commits
* git status -->to see files in the tracked and untracked area
* git restore --staged File --> to unstaged
* git push --> to push all files which are in the tracked area to remote(GitHub)
* git pull --> it is a combination of `git fetch + git merge `
* git fetch --> It will just fetch the commit, it won't merge the commit to the repo(local) you have to do again git merge.
* git merge -->takes all the commits history from develop branch to the target branch.
* git rebase --> Make all commits into a single commit(squash).
* git stash --> to take current workspace backup
* git stash apply apply@(0) --> to bring back stashed changes.

# scenario:
1.
you have pushed your code with 3 commits to remote and in your local you did rebase (rebase will make all commits into a single commit) and when you do a push it won't allow since remote has 3 commits and local which you are pushing has single commit, in this case, we use(**force pus**h)` git push -f `

2.
suppose two developers working on the same branch one developer pushes some changes to the remote and when 2nd developer tries to push his code he will get an issue because since the code changes whatever the developer had done is not there in the developer2 code(local) so we have to do a git pull and do git push.



