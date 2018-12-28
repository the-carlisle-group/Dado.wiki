AcreFlow is a radically simplified Git branching model and workflow designed for small teams of APL programmers. It is based on OneFlow by Adam Ruka ( https://www.endoflineblog.com/oneflow-a-git-branching-model-and-workflow ).

AcreFlow is designed for projects where each production release is based on the previous production release. Older versions versions may be maintained as well, but patches to old versions should be an exception and not the rule. Patches to the current version are incorporated into current delelopment, but patches to older versions are not. Thus, while it is possible to maintain old versions, and to patch them as many times as necessary, it is not encouraged.

AcreFlow has a small set of functions that thinly sit on top of Git to support the workflow.    

## Branches
AcreFlow has one permanent, public branch named the **master** and two types of temporary, private branches: **feature**, and **release**.

### Master Branch
The *master* branch is the only permanent, public, eternal branch. All other branches are temporary, local, and are merged to the master when appropriate and then deleted. In general, no work is ever done directly on the master branch. The master branch is **always** deployable. We can cut a release at any time, after any feature branch is merged into the master.  A release is an easy, one-click operation. 

### Feature Branches
Feature branches are where almost all work gets done. All work for the upcoming release gets done in feature branches, from new features, minor enhancments, cleanup and refactoring, and bug fixes. Features branches should generally be named for the task in question, but often we don't know precisely what we are going to work on, so there is nothing wrong with naming it WIP for work in progress, or some such. The name of the branch is temporary and local anyway, and a final commit message will describe the feature. 

### Release Branches 
Release branches are extremely short lived.
For new releases, no manual work is performed on a release branch. They only purposes of a release branch is to have a tagged commit on the master that records the new version number.  Acre flow handles this all automatically.

From time to time, however, we may need to patch an old version. In this case, a release branch is created manually, the bug is fixed, tests run, and then it is merged back to the master. This is the only time that manual work is done on a release branch.

