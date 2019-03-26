### Setup

(Modified from [`spacetelescope` Style Guide](https://github.com/spacetelescope/style-guides/blob/master/guides/git-workflow.md))

To ensure the stability of this complex package, we will only make changes to ExoCTK via pull requests from our personal forks. To contribute to the `ExoCTK` project, you must first set up your own fork on Github. To do so, complete each of the following tasks **only once**: 

1. Create a personal fork of the repo by clicking the `Fork` button on the repo landing page.

2. Make a local copy of your personal fork by cloning the repository (e.g. `git clone https://github.com/<username>/ExoCTK.git` by clicking the green "clone or download" button.).

3. Point your fork to the `upstream` `ExoCTK/ExoCTK` repository with `git remote add upstream https://github.com/ExoCTK/ExoCTK.git`.

Now you are ready to roll.

### Make changes to the repo

Once your local fork is setup following the instructions above, the workflow to make any changes in the software should be as follows:

1. Create a branch on the cloned personal fork to develop software changes on.  Branch names should be short but descriptive (e.g. `new-database-table` or `fix-ingest-algorithm`) and not too generic (e.g. `bug-fix`).  Also consistent use of hyphens is encouraged.
    1. `git branch <branchname>` - you only need to do this when you first create your branch. 
    2. `git checkout <branchname>` - you can use this command to switch back and forth between existing branches.
    3. Perform local software changes using the nominal `git add`/`git commit -m` cycle. 
       1. `git status` -  allows you to see which files have changed. 
       2. `git add <new or changed files you want to commit>`
       3. `git commit -m 'Explanation of changes you've done with these files'`

2. Push the branch to the GitHub repository for the personal fork - this will deliver all committed changes to the branch version on the web which makes it accessible to other team members. The following are the commands to do this:
    1. `git push origin <branchname>` for your first push, or
    2. `git push <branchname>` will also work after the first push of your branch. 

3. On the `ExoCTK` `ExoCTK` [GitHub repository](https://github.com/ExoCTK/ExoCTK), create a pull request - there is a button for that on the previous linked page.  You will want to set the base fork pointing to `ExoCTK:master` and the `head` fork pointing to the branch on your personal fork (i.e. `username:branchname`).  Note that if the branch is still under heavy development, you can put `WIP:` at the beginning of the pull request title to signify that the pull request is still a work in progress (i.e. `WIP: Example Pull Request Title`).  Not until the `WIP:` tag is explicitly removed will the pull request be deemed 'mergable'. 

4. Be sure to update needed documentation before completing the next step! You can find instructions on what to update [here](https://github.com/ExoCTK/exoctk/wiki/Documentation-and-Tutorial-Workflow-Plan).   

5. Assign the pull request a reviewer, selecting a member of the `ExoCTK` team (preferably @hover2pi or @jfowler).  They will review your pull request and either accept the request and merge, or ask for additional changes.

6. Iterate with your reviewer(s) on additional changes if necessary. This will involve addressing any comments on your pull request which can be found on this [webpage](https://github.com/ExoCTK/ExoCTK/pulls). 

7. Once the pull request has been accepted and merged, you can delete your local branch with `git branch -d <branchname>`.

### Keeping your fork updated
If you wish to, you can keep a personal fork up-to-date with the `ExoCTK/ExoCTK` fork by fetching and rebasing with the `upstream` remote:
1. `git checkout master`
2. `git fetch upstream master`
3. `git rebase upstream/master`

### Collaborating on someone else's fork
Users can contribute to another user's personal fork by adding a `remote` that points to their fork and using the nominal forking workflow, e.g.:

1. `git remote add <username> <remote URL>`
2. `git fetch <username>`
3. `git checkout -b <branchname> <username>/<branchname>`
4. Make some changes (i.e. `add/commit` cycle)
5. `git push <username> <branchname>`