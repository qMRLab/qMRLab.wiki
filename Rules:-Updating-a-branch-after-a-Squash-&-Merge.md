![](https://docs.microsoft.com/en-us/vsts/git/_img/regular_branch_merge.png)

[Squash & Merge](https://github.com/blog/2141-squash-your-commits), the default merge option for qMRLab pull requests, combines all individual commits from a branch into a single commit during the merge.

If you are working on a branch that was originally branched off one that has since been Squashed & Merged, you will likely notice that all the individual commits from that branch are still in yours, but not in master. In the [branches page](https://github.com/neuropoly/qMRLab/branches), it will appear as if you are several more commits ahead of master than you may really be.

To update your branch for a new pull request, here are some general workflow guidelines:

* Checkout master (`git checkout master`), and pull master from origin (`git pull origin master`).
* Checkout your working branch (`git checkout __branch__`)
* Merge master into your branch (`git merge master __branch__`)

At this stage, you may encounter some conflicts that need to be resolved. A `git status` command will list the files that need to be resolved from conflicts.

If the files that are unmerged are text-based (e.g. MATLAB files), open the file in a text editor and resolve the lines that are in conflict. [See here](https://help.github.com/articles/resolving-a-merge-conflict-using-the-command-line/) for more details on how to do so.

If the files that are unmerged are compiled (e.g. images), you will have seen messages like `warning: Cannot merge binary files: ` during the merge command, and you will have to choose whether you want to keep the current branch's file, or the master branch's file. **You should only keep you current branch's compiled file if you worked on it in your branch, otherwise always keep the master's file**.

To keep the master file, execute `git checkout --theirs -- /__folder__/__file__` for each file. To keep your branch file, execute `git checkout --ours -- /__folder__/__file__`. Do this for every file, then add them (either individually, or with all of them with `git add .` if applicable)

Finish your merge with a commit (e.g. `git commit -m "Merge from master"`).

Your branch should now be ready for it's own pull request! Note that on the pull request page, all of the commits from the original branch will still show, however, the Files Changed pager should reflect only the changes that are different between your current branch and master. 

Important: When your pull request is ready to be Squashed & Merged, make sure to edit the commit message in the box (after clicking the Squash & Merge button) so that it does not contain all the redundant commit messages that were already merged into master in the previous pull request. 
