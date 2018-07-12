----
*A few useful tips on using GitHub.*
----
## Cloning a Repository
This is used to copy from a github repository to your local macche
```
git clone [REPOSITORY NAME]
git clone https://github.com/obrianimo/AGRA-KMS.git
```
## Reverting mistakes

Reverting a single mistake...
```
git log
git revert __COMMIT_NUM__   # copy from log; start from the top most commit and work down until all commits are reverted
``` 
## Reverting local code to github's code...
```
git fetch origin
git reset --hard origin/__BRANCH_NAME__
```
Examples
 
`git reset --hard origin/master`
`git reset --hard origin/dev`
  
## Keeping everything clean and happy

_Make sure master is up to date_
```
git checkout master 
git pull origin master   # brings master upto date with what is in github
```
_Rebase local branch to remote branch (e.g. pull in others work)_
```
git checkout my_branch
git rebase my_branch     # I use pull in Tower with rebase checked
```

_Rebase local branch to master_

```
git checkout my_branch
git rebase master        # pull master first (see 'Make sure master is up to date' above)
```
_if you get message about being X behind and Y ahead, do the following to sync everything back up_
_NOTE: used when my_branch has been pushed to github and subsequent changes were made to master_
```
git push --force-with-lease origin my_branch
```
Squash multiple commits to one ([reference|https://github.com/ginatrapani/todo.txt-android/wiki/Squash-All-Commits-Related-to-a-Single-Issue-into-a-Single-Commit])
```
git checkout my_branch
git log                  # count number of commits since branch creation
git rebase -i HEAD~3     # replace 3 with the number of commits
```
_in editor, leave first line as pick; change all other lines to s_

```
git push origin my_branch --force
```
Just want to change the latest commit message?
```
git commit --amend
``` 
---- 

### Create a new local git repository

_Navigate to the project main directory._
_Execute git init command_
```
$ git init .
```
 

----

### Working with Branches

_Listing branches__

_List all branches on localhost_
```
$ git branch
* master
  v1.1_bugs
  v2.0_dev
NOTE: * means that master is the active branch in the local git repository.  Any changes will go to the active branch.
```
 

_Listing all branches on remote_
```
$ git ls-remote --heads <remote-name>
$ git ls-remote --heads origin
d83fc4d63484c4e8ca62793d3eb14f4c3dce74c7    refs/heads/development
ab079b4e6caf22b4a52475df5152f6f6026d3cb2    refs/heads/fix_15_put_sensitive_data_in_env
584917d29b8b556d5e4ca3808eed18f21b689391    refs/heads/master
``` 

_Listing all tags on remote_
```
$ git tag -l
``` 

### Creating branches

_Adding a branch on localhost_
```
$ git branch __NEW_BRANCH_NAME__
$ git branch v2.0_bugs
``` 

_Switching branches_

_Switching to a different branch on localhost_
```
$ git checkout __LOCAL_BRANCH_TO_MAKE_ACTIVE__
$ git checkout v2.0_dev
$ git branch
  master
  v1.1_bugs
* v2.0_dev
```
_NOTE: * means that v2.0_dev is now the active branch in the local git repository.  Any new commits will go to the active branch._ 

_OR Add and Switch in one command
```
$ git branch
* master
$ git checkout -b _LOCAL_BRANCH_TO_ADD_AND_MAKE_ACTIVE_
$ git checkout -b v2.0_dev
$ git branch
  master
* v2.0_dev
``` 

_Switching to a remote branch_
```
$ git checkout -b _LOCAL_BRANCH_NAME_ --track _REMOTE_REPO_NAME_/_REMOTE_BRANCH_NAME_
$ git checkout -b fix_15_put_sensitive_data_in_env --track origin/fix_15_put_sensitive_data_in_env
``` 

_Switching to a remote tag_
```
$ git checkout tags/_REMOTE_TAG_NAME_ -b _LOCAL_BRANCH_NAME_
$ git checkout tags/9.7.0 -b 9.7.0_bug_fixes
``` 

_Switching to a specific commit_
```
$ git checkout -b _LOCAL_BRANCH_NAME_TO_CREATE_ _COMMIT_ID_FROM_GITHUB_
$ git checkout -b esmis_pinned ea3d5ed039edd6d4a07cc41bd09eb58edd1f2b3a
``` 

_Pushing to a branch_ 

*Reference:* [git push|https://git-scm.com/docs/git-push]

``` 
$ git push __REMOTE_REPO_NAME__   __LOCAL_BRANCH_TO_PUSH__
$ git push github v2.0_dev
``` 

_Pulling from a branch_ 
```
Same steps as pulling master from github.  Except the last step...
$ git pull __REMOTE_REPO_NAME__   __REMOTE_BRANCH_TO_PULL__
$ git pull github v2.0_dev
``` 

_Merge changes into local branch_

_Merge changes in master into my branch_

_Make sure master is up to date. 

* Use checkout to get the master from the local git repository
* Use branch to confirm in correct branch
* Use pull to merge master in remote github repository into the local working copy of master
* Use push to move all local commits to the remote github repository
```
$ git checkout master
$ get branch
* master
  v1.1_bugs
  v2.0_dev
$ git pull github master
```
_Switch to repository you are merging master changes into and merge_
```
* Use checkout to switch to branch receiving the merge
* Use branch to confirm in correct branch
* Use merge to merge master into active repository (i.e., v2.0_dev)
$ git checkout v2.0_dev
$ git branch
  master
  v1.1_bugs
* v2.0_dev
$ git merge master
```
_NOTE: If there are no conflicts, it merges changes in master into the active branch which is v2.0_dev.  Conflicts get markers representing the conflicts in the offending files, which need to be resolved by hand in an editor._

 

_Making a Pull Request_

_Create the new branch in which to work..._

* Clone master from github OR checkout if already cloned to local git repository.
* Pull to sync github master and local master. (Resolve any conflicts. push and pull if needed)
* Create a branch in the local git repository from local master branch.
```
$ git checkout master
$ git branch
* master
  v1.1_bugs
  v2.0_dev
$ git pull github master
$ git branch v2.1_dev
$ git checkout v2.1_dev
$ git branch
  master
  v1.1_bugs
  v2.0_dev
* v2.1_dev
```
_Make changes to branch._

* Write tests.
* Code.
* Run tests.
* When all tests pass...

_Follow steps for merging master into the branch to make sure master hasn't changed.  Resolve conflicts if needed.  push and pull if needed._

_Push new branch to github_
```
$ git push github v2.1_dev
``` 

_Log in to github, create pull request_

* Go to main page for project.
* Use pull down for branches to select the new branch (e.g. v2.1_dev)
* Click big green button "Compare and Pull Request"
* On next page, fill in description and click big green button "Make pull request"
* Verify tests complete and pass
