This is just only one way to ensure all your branches are up to date with the master branch, meaning less conflicts to resolve :) 

Note: `git rebase` or `git squash` may work, but make sure to only use it if you are crystal clear on what you are doing.

The basic idea of this git workflow is as follow:

* Pull from **remote** master to **local** master
* Merge **local** master to your own local branch
* Create another local branch from your own personal local branch for a specific feature
* Work on the feature on that new branch
* Commit, create upstream of that feature branch and push
* Create and review pull request
* Merge changes from pull request to **remote** master
* Repeat

# Detailed Steps 

***

1) (Before starting to work on your feature) From your local master branch, pull from remote master branch to ensure all changes are up to date. 
`(git checkout master -> git pull origin master)`

2) Switch over to your own local branch `(git checkout <<yourbranch>>)`, or create one if you have not done so, and merge master to your own branch `(git merge master).`

3) (Optional) Resolve conflicts, if any.

4) Create another local branch (from your own personal branch) using this pattern and git command 
`git checkout -b <firstNameInitial_LastName/featureName>`
(i.e: `git checkout -b knguyen/navbar`)

5) Start working on your feature on your newly created feature branch

6) When committing, add the URL of the trello ticket you worked on to the message `git commit -m "https://trello.com/c/LzqFWhck This is a new commit"`

7) Once you are done with the feature, commit and push it to the remote repository `git push -u origin <firstNameInitial_LastName/featureName`

8) Create a pull request (PR) on Github and add 2 reviewers to ensure there are no conflicts or problems with your branch before merging with master.

9) Once merged to master, repeat step 1 - 8 for your next feature.

Feel free to delete your own unused remote branches once you are done with specific feature. 

***
## [Git Interactive Practice site] (https://learngitbranching.js.org/)