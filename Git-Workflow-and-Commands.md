# Workflow
Below is the workflow copy-pasted straight from the Assignment 1 brief, with instructions in-between. A lot of these steps you probably already knew how to do but they're left in for completeness.

WORK IN PROGRESS

* Fork and clone the main project repository: <br>
Forking is as easy as clicking Fork. To clone, copy your fork's URL and, in git bash, run `git clone <URL>` where you'd like to clone the repo.
* Create a new feature branch every time you start work on a new issue. Feature
branches should have descriptive names. You should branch from master. <br>

* Make your changes in the feature branch in your local clone. If the change is large,
consider using a feature flag and multiple pull requests.
* Update your local repository with the most recent code from the main repository.
Remember to rebase often – don’t wait until all changes have been made.
* Test your changes – run all existing tests and any new tests you have created, run the
code and make sure the application works as expected.
* Create a pull request. The pull request should have a title which summarizes the
changes. The body should provide more details about what changes have been made
and should reference the number of the associated issue, eg "Fixed synchronization
issue closes #123". The title of the pull request should not just reference the issue
number – it should succinctly describe the actual changes.
* Another team member must review and approve of the pull request.
* Once the reviewer approves the pull request, they can merge your contribution into the
main repository. Do not merge your own pull requests. Your team may give all
contributors merge access or decide to allow only a subset of team members to merge
contributions. This should be agreed upon by all team members and documented in the
project documentation. 