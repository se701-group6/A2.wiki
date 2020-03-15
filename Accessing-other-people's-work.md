## Adding their repo

Your local repo is set up with two remotes, `origin` being your fork and `upstream` being the base repo. These remotes are simply references to other copies of the repo that we've told git about. So if you want to see your colleagues' branches, you need to add their forks as other remotes.

You can do this with `git remote add <name> <url>`. \<name> can be anything you want - the person's GitHub username is probably most useful. For instance, if you wanted to see Vanessa's branches, you'd do 

```bash
git remote add vee-christella https://github.com/vee-christella/A1.git.
```

Now if you do `git remote -v` (to list the remotes verbosely) you'll see something like: 

![](https://raw.githubusercontent.com/margeobur/LetsWorkSomethingOut/master/images/remotes.png)

### Checking out branches

Now we can download the data for all the branches on her fork and take a look at all the branches we have access to

```bash
git fetch vee-christella

git branch -al
```

![](https://raw.githubusercontent.com/margeobur/LetsWorkSomethingOut/master/images/branches.png)

Say you want to look at `feature/homepage-transaction-list`. You'd do

```bash
git checkout --track remotes/vee-christella/feature/homepage-transaction-list
```

This will set up a branch on your *local* repo (not your fork) with the same name and copy all the commits. `--track` tells git that you want to use the remote branch (the one on Vanessa's fork) to retrieve updates. So if she pushes more commits to her fork on that branch, you can do `git pull` with `feature/homepage-transaction-list` checked-out and it will update the branch just like it usually does.

If you wanted to do some work on top of that, you can branch from it (you'll need to use a different name for your branch). If your colleague does make more commits, you'll probably want to rebase. Follow a similar workflow for updating from the base repo:

```bash
# Checkout your colleague's branch
git checkout feature/homepage-transaction-list

# Get the latest changes
git pull

# Go back to your branch
git checkout <branch-name>

# Rebase
git rebase feature/homepage-transaction-list
```