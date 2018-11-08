

This page describes out to create a branch for changes to the obrianimo/AGRA-KMS repository

### Make sure that the code on your local machine is up to date

To check to see which branch you are running on, type:
`git branch`

This will show a list of branches in your local repository.  The current branch will show an asterisk in front of the active branch as follows:
```
Johns-MacBook-Pro-2: git branch
* master
  sidekiq
Johns-MacBook-Pro-2:
```

If it does not show that you are on the master branch, enter the following two commands:
``` 
git checkout master 
```
Even if you are already on the master branch it is a very good idea to pull the latest code from github into your local repository with the following command

`git pull origin master`

### Next, create a branch for your work.  
The example below uses a branch called mypatch. Change that to represent the work that you will be doing.
`git checkout -b mypatch`

# Make your changes
Edit the files that you need to change, then once done, add and commit the files to your local repository.  Do
this for all of the files that you have changed (the example only show a file called somefile.txt).

```
git add somefile.txt
git commit -m "reason for change" somefile.txt
```
### push your changes from your local repository to github
`git push origin mypatch`

 
### Go to the github site and create a pull request
Select the "New Pull Request" button as shown on the image below

[[images/NewPullRequest.png]]

This page will allow you to create a Pull Request which will merge your branch (shown as "test" in the image) with the master branch.  Select the "base fork" box and make sure that it has "obrianimo/AGRA-KMS" and the select your branch name for the box on the right.  If all goes well you will see a "Able to Merge" message in green.  Then select, "Create Pull Request"

[[images/ComparingChanges.png]]

On the Open a Pull Request page, Enter in a message in the Pull Request title and a comment if desired, then click on "Create Pull Request"

[[images/OpenPR.png]]

###  Merge the Pull Request to Master

content to be added