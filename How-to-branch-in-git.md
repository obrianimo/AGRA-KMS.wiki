# check out the dev branch, so that we branch from that
git checkout dev

# create a local branch for the fix of feature
# if it is a bug, prefix with fix, otherwise, prefix with "feature"
git checkout -b fix-66_batch_private dev

#
# make code changes, when code is complete, stage locally
git commit -am "Fix 66 - Make permission form default to private visibility for batch edit"



This page describes out to create a branch for changes to the obrianimo/AGRA-KMS repository


#### Make sure that the code on your local machine is up to date

### Check to see which branch you are running on
`git branch`
If it does not show that you are on the master branch, enter the following two commands
``` 
git checkout master
git pull origin master
```
### Next, create a branch for your work.  
The example below uses a branch called mypatch. Change that to represent the work that you will be doing.
`git checkout -b mypatch`

# Make your changes
Edit the files that you need to change, then once done, add and commit the files to your local repository.  Do
this for all of the files that you have changed (the example only show a file called somefile.txt.

```
git add somefile.txt
git commit -m "reason for change" somefile.txt
```
### push your changes from your local repository to github
`git push origin mypatch`

 
### Go to the github site and create a pull request
 