The **master** branch has to be in a runnable state at any time.

### The overall flow of Gitflow is:

* A **develop** branch is created **from master**
* A **release** branch is created **from develop** > When the release branch is done it is merged into develop and master.
* A **feature** branch is created **from develop** > When a feature is complete it is merged into the develop branch.

If an issue in master is detected a hotfix branch is created from master, once the hotfix is complete it is merged to both develop and master.

https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow

### Issues
When working on an issue the issue number should be mentioned in the branch e.g.<br>
``#19-a-small-description``.

The commit should also reference the issue number and should look like this e.g.<br>
``#19 Add delete method in help-requester service``