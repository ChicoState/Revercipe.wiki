# Git Commands/Workflow 

## When beginning a new feature:

> git checkout master
> git pull

This will ensure that you have the latest code. 

## Starting a new feature branch

> git checkout -b feature/[name-of-feature-branch]

Complete work for feature on this branch. Ensure that large additions are broken down into the appropriate amount of commits.

## When ready to push up to the repo

> git checkout master
> git pull
> git checkout feature/[name-of-feature-branch]
> git merge master

Get latest code from repo and merge into your feature branch. This will allow us to handle merge conflicts before we push up our code. 

## After merge is complete

> git add file1 file2 file3
> git commit -m "Commit message"
> git push --set-upstream origin feature/[name-of-feature-branch]

## After push is complete

Navigate to the Revercipe Github Repository and create a pull request for your recently pushed feature branch. Ensure there are no conflicts and merge your code into the master branch. 

**Update Log**

Initial creation of log (Brent Deaver 09/24/20)

 
