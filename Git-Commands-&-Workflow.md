## When beginning a new feature

```
git checkout master
git pull
```

This will ensure that you have the latest code. 

## Starting a new feature branch

```
git checkout -b feature/[name-of-feature-branch]
```

Complete work for feature on this branch. Ensure that large additions are broken down into the appropriate amount of commits.

## When ready to push up to the repo

```
git add -u   /* Add all modified files */
git commit -m "Commit message"
git checkout master
git pull
git checkout feature/[name-of-feature-branch]
git merge master
```

Add all files and commit, then get the latest code from the repo and merge into your feature branch. This will allow us to handle merge conflicts before we push. 

## After merge is complete

If there are files to commit 

```
git add -u
git commit -m "Commit message"
git push --set-upstream origin feature/[name-of-feature-branch]
```

If there are no files to commit

```
git push --set-upstream origin feature/[name-of-feature-branch]
```

## After push is complete

Navigate to the Revercipe Github Repository and create a pull request for your recently pushed feature branch. Ensure there are no conflicts and merge your code into the master branch. 


## After merge is complete

Navigate to the Branches tab on the Revercipe Github Main Page and delete your recently merged feature branch. This will allow us to keep our branch history organized. 


**Update Log**

Initial creation of log (Brent Deaver 09/24/20)

Changed when we are supposed to commit initial changes before the merge with master. Files you've updated and files involving the resolved merge should be two separate commits (Brent Deaver 10/04/20)

