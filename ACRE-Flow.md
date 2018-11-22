# AcreFLow
## Introduction
AcreFlow is a radically simplified Git branching model and workflow designed for small teams of APL programmers. It is based on OneFlow by Adam Ruka ( https://www.endoflineblog.com/oneflow-a-git-branching-model-and-workflow ). In fact AcreFlow *is* OneFlow, with some additional simplifying assumptions.

AcreFlow is designed for projects where each production release is based on the previous production release. The current production release may be patched as many times as necessary until the next release comes out. Older versions versions may be maintained as well, but patches to old versions should be an exception and not the rule. Patches to the current version are incorporated into current delelopment, but patches to older versions are not. Thus, while it is possible to maintain old versions, and to patch them as many times as necessary, it is not encouraged.

AcreFlow has a small set of functions that thinly sit on top of Git to support the workflow.    

## Branches
AcreFlow has one permanent, public branch named the **master** and three types of temporary, private branches: **feature**, **release**, and **patch**.

### Master Branch
The *master* branch is the only permanent, eternal branch. All other branches are temporary and are merged to the master when appropriate and then deleted.

### Feature Branches
Feature branches are where almost all work gets done. All work for the upcoming release gets done in feature branches, from new features, minor enhancments, cleanup and refactoring, and bug fixes. Features branches should generally be named for the task in question, but often we don't know precisely what we are going to work on, so there is nothing wrong with naming it WIP for work in progress, or some such. The name of the branch is temporary anyway, and a final commit message will describe the feature. So don't worry about the name. The **NewFeatureBranch** function creates a new feature branch and changes us to that branch:  

~~~
      NewFeatureBranch 'Add new widget'
~~~

This creates the branch 'feature/Add-new-widget'. We can now get to work on this branch, implementing our feature. From time to time we may commit our changes using the **Commit** function: 

~~~
      Commit ''
~~~
 
It is a good practice to commit often so that your working directory is clean and it is easy to switch branches. There is no need to provide a commit messsage. AcreFlow will automatically provide the message 'Save point'. No significance should be attached to these individual commits as they will all be subsequently squashed into a single commit. (If your feature requires multiple significant commit messages, you should think about breaking it up into multiple feature branches).

When the feature is complete, all commits should be squashed using the **Squash** function. At this point, a meaningful commit message should be specified: 

~~~
      Squash 'meaningful commit message'
~~~

Now our feature branch has only one commit that is not on the master. However, the master may have been updated by others (or ourselves) since we branched, so we use the **RebaseFeatureBranch** function to incorporate these commits:

~~~
      RebaseFeatureBranch ''
~~~

When we created our feature branch it was *based* on the master at that time. The master may now have advanced with other commits by other team members. This *rebases* our feature branch on the master as it is now, and applies our changes. **There is potential for conflict here.**  If there are conflicts, they must be resolved, and then rebase completed using the RebaseContinue function: 

~~~
      RebaseContinue ''
~~~ 

Once we have resolved the conflicts and finished rebasing with RebaseContinue (or if there were no conflicts) our branch now has a single commit right on top of the most recent commit on the master, and we are ready to merge using the **MergeFeatureBranch** function:

~~~
      MergeFeatureBranch ''
~~~ 

This does a fast-forward merge, placing our single commit onto the master branch, and then deletes our feature branch. 

 
### Release Branches 
From time to time, we need to release a version. This is done with **NewReleaseBranch** function: 

~~~
      NewReleaseBranch '2.0.0'
~~~

This creates a new branch release/2.0.0. The release should be higher than any previous release, and the patch number should be 0. Once we have completed whatever work necessary for the release (perhaps just bumping up the release number in a configuration file or function) we merge to the master:

~~~
      MergeReleaseBranch ''
~~~

This creates a single commit, with the commit message 'Version 2.0.0', tags it '2.0.0', and merges it to the master branch. It may also create a merge commit if additional feature branches have been added to the master in the meantime. Regardless, there should be no merge conflicts. The release branch is then deleted.

### Patch Branches
Patch branches are used to patch the current release or a previous release. An existing version tag must be provided to the **NewPatchBranch** function:
~~~
      NewPatchBranch '3.2.1'
~~~
This creates a new branch named 'patch/3.2.2'. AcreFlow automatically bumps up the patch number by 1.  Once work is completed, the **MergePatchBranch** function merges the patch branch to the master: 

~~~
     MergePatchBranch ''
~~~

This creates a commit with the commit message *Patch 3.2.2*, and a merge commit with the message *Merge branch 'patch/6.0.3'*  If the patch is made to the current version, then a regular merge is done, and the changes are merged into the tip of the master branch. Thus bug fixes to the current version are propagated to the master. If the patch is made to an old version, then the merge is done with "-s ours". This merge stragegy keeps the history of the patch branch (just the one, squashed commit), but does not merge any changes into the master.

Thus, if you fix a bug in the current version and issue a patch, you will have fixed the bug in the master branch. But if you need to fix the same bug in older versions, you must do them each individually.

## Best Practices

### Avoid Long-lived Feature Branches
All branches should be as short-lived as possible. However, from time to time, you may have a feature branch that takes a relatively long time to complete. To avoid the potential of one, big, complex rebase when the feature is complete, you should squash and rebase regularly before merging to the master.     

### Avoid Conflict
If you regularly have lots of conflicts when you rebase, you are doing it wrong. Keep your team small. Keep your functions small. Divide features into the smallest useful unit. Have clearly defined responsibilities. Comunicate with your team members; if you are going to refactor dozens of functions across areas where other people commonly work, let them know and do it over the weekend or when they are on vacation.
