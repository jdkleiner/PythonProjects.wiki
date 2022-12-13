
```
git pull origin master
git checkout -b "dev_branch_name"
git add -A
git commit -a -m "Commit Message""
git -c http.sslVerify=false push origin master

# rename a branch while pointed to any branch
git branch -m <oldname> <newname>

# create a new branch from an existing branch
git checkout -b <new_branch> <old_branch>

# see all tracking branches
git branch -vv

# ssh tokens

# pull remote branch to local
# if jk_branch exists on the remote repository, but not on your local branch, you can simply type:
git switch jk_branch

# pull requests for forked repos
forked from respec/HSPsquared
 Upstream -> origin -> clone
 In GitHub -> specify which repo for pull request
```