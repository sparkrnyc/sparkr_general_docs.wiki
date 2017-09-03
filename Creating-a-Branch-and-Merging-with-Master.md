Because you can work on several issues at a time, in order to properly develop and test an issue, you need to isolate work on one issue from the work on another issue. You can isolate work on an issue by working in a branch. You can push changes in a branch to the main master by merging a branch with the master. 

1. To create a new branch and checkout the new branch, use 
```
git checkout -b <new-branch>
```
which is shorthand for 
```
git branch <new-branch>
git checkout <new-branch>
```
2. Now make changes, add changes to your index and commit changes,
3. Then switch back to the master,
```
git checkout master
```
4. Merge the new-branch with the master
```
git merge <new-branch>
```
5. Delete the branch new-branch
```
git branch -d <new-branch>
```

# More info

* [[Git Branching - Basic Branching and Merging|https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging]] 