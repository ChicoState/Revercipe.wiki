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
git checkout master
git pull
git checkout feature/[name-of-feature-branch]
git merge master
```

Get the latest code from the repo and merge into your feature branch. This will allow us to handle merge conflicts before we push. 

## After merge is complete

```
git add file1 file2 file3
git commit -m "Commit message"
git push --set-upstream origin feature/[name-of-feature-branch]
```

## After push is complete

Navigate to the Revercipe Github Repository and create a pull request for your recently pushed feature branch. Ensure there are no conflicts and merge your code into the master branch. 


## After merge is complete

Navigate to the Branches tab on the Revercipe Github Main Page and delete your recently merged feature branch. This will allow us to keep our branch history organized. 


**Update Log**

Initial creation of log (Brent Deaver 09/24/20)

