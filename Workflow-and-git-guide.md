## Workflow and git help

### Set up
1. Fork the repo to your own GitHub account.
2. Clone it onto your local working environment.
    ```
    git clone https://github.com/[Your GitHub Username]]/A1.git
    ```
3. Set the repo to track upstream to the main repo.
    ```
    git remote add upstream https://github.com/SOFTENG701G1/A1.git
    ```
4. You can use `git remote -v` to check the upstream has been added.

You are now good to start working on stuff!

### Working on a issue
1. Make a branch on your local repo, for example:
    ```
    git checkout -b <name-of-branch>
    ```
    I recommend prefixing your branches and naming them like `feature/split-bills-evenly` or `bug/not-able-to-press-button`.

2. Work on the feature on your branch, making commits (with `git add` and `git commit`) as needed. You can use `git branch` to list all branches and `git checkout <branch-name>` to navigate between branches.

3. You can update your fork's `master` branch to get changes from the main repository using `git fetch`, checkout to master and then use `git merge` (NOTE: someone confirm this works, I think it's right but haven't done it myself yet).

4. When you are ready to merge your code into master, rebase your branch ontop of the most recent version of master. To do this, make sure your master is up to date. Then `git checkout` to your branch and use `git rebase master`.

5. Test your branch works as expected and it builds/all tests pass. Push your changes up to your fork with `git push`. 

6. Open a pull request on GitHub from your branch to the `master` branch of `SOFTENG701/A1`. Make sure to put "fix #123" or "closes #123" in the description or a commit message so it automatically links and closes the issue.

7. Get at least 2 people to do a code review. Any fixes you push up from your local branch should be added to the PR.

8. Have another team member merge the PR when it is ready. You must have at least 2 other team members approve your PR to have it merged.

### Raising a new issue
If you have identified a new feature or bug to add, discuss it with someone else first to confirm before logging it. Also let the managers know so they can assign it.

Make sure to follow the issue templates and include all required information.

Issues should be tagged `documentation`, `front-end`, `back-end`, `bug`, `feature` as appropriate [to be confirmed once we sort out a labelling system].

### Other useful git things
* An interactive rebase is very useful to clean up your code before pushing if you have bad commit messages or want to squash commits. Use `git rebase -i HEAD~<number-of-commits>`. For example, if I wanted to squash the last 2 commits I would use `git rebase -i HEAD~2`. Then you can follow the commands that appear on the terminal (feel free to ask for help if you get lost rebasing or Google can help).
* Don't ever rebase and push if the code has already been pushed before!