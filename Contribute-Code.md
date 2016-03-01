### We use rebase based workflow: 
Quick presentation: http://emmajane.github.io/rebasing-workflow/#/0/43

How to rebase: https://help.github.com/articles/using-git-rebase/

####general commit process
1. Create branch
2. Work on branch
3. Get your branch up to date using: 
   
   `git rebase master`
4. Squash commits: 

   `git rebase -i HEAD~5`
   squash related commits and add `PR-URL` and (sometimes) `Fixes` to the remaining commits. `PR-URL` and `Fixes` should be full links to relevant GitHub PR and Issues accordingly.
5. Create pull request
6. Update code according to review
7. Add `Reviewed-By: <reviewer-name>` fields to the commits using 

   `git rebase -i HEAD~2`
8. Push new code: 
   
   `git push -f origin <mybranch>`
9. Land the commit on master:

   `git checkout master`
   
   `git merge <mybranch>` (generally use fast forward, should be the default option, otherwise use `--ff-only` if you want a merge commit add `--no-ff`

   `git push` to master

####commit requirements:

* The Travis CI checks should pass.
* ...

####merging

1. Create new branch
2a. Rebase commits from relevant fork to branch using: `git rebase -i fork-branch` (delete unwanted commits)
2b. Cherry pick individual commits: `git cherrypick commit`
3. create pull request as before


