# AcreFLow
## Introduction
AcreFlow is a radically simplified Git branching model and workflow designed for small teams of APL programmers. It is based on OneFlow by Adam Ruka ( https://www.endoflineblog.com/oneflow-a-git-branching-model-and-workflow ). In fact AcreFlow *is* OneFlow, with some additional simplifying assumptions.

AcreFlow is designed for projects where each production release is based on the previous production release. The current production release may be patched as many times as necessary until the next release comes out. Older versions versions may be maintained as well, but patches to old versions should be an exception and not the rule. Patches to the current version are incorporated into current delelopment, but patches to older versions are not. Thus, while it is possible to maintain old versions, and to patch them as many times as necessary, it is not encouraged.

AcreFlow has a small set of functions that thinly sit on top of Git to support the workflow.    

## Branches
AcreFlow has one permanent, public branch named the **master** and two types of temporary, private branches: **feature**, and **release**.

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

 
### Version Branches 
From time to time, we need to release a new version or a patch to an existing version. This is done with **NewVersionBranch** function: 

~~~
      NewVersionBranch '2.0.0'
~~~

There is generally a slightly different process for a new release and a patch to an existing release. For a new release (x.y.0), all of the work and testing has been done on feature branches that have been previously merged to the master. For a new release, the only thing that happens to the source code on the version branch is that the version number is bumped up. For a patch to an existing release, the version must be bumped, the bug must be fixed, a new test perhaps written, (and tests run, etc.).   


In this example, if version 2.0.0 does not exist, this creates a new branch version/2.0.0. If the version already exists then the branch would be named version/2.0.1. Once we have the new version branch, there should be one very minor change: just bumping up the version number in a the configuration file (or in a function) (??? Why not do this automatically? If we know were the version goes, just do it!) . There should be few, if any, other changes to the code base. Creating a new version should be a very lightweight task, it should take no time. (Note there will generally be additional build routines performed - more on that in a moment.) Now we commit the change and tag the version using the **TagVersion** function: 

~~~
      Commit ''
      TagVersion ''  
~~~

This squashes the commits (usually just the one minor change to the version, but there could be more) into a single commit with the commit message "Version 2.0.0", and tags it "2.0.0". Now we have an official commit id for the version. 
At this point we may run any additional build routines, or they may be run at any time later. 
Finally, we merge the version into the master branch using the **MergeVersionBranch** function:

~~~
      MergeVersionBranch ''
~~~ 

## Best Practices


### Avoid Patches
AcreFlow is designed for new releases and patches to the existing release. Generally each release should be an increment of the minor version or the major version, for example 1.0.0, 1.1.0, 1.2.0, 2.0.0, 2.1.0, etc. From time to time, it may be necessary to patch the current release, for example 2.1.1, but in general a new release 2.2.0 is preferred. 

AcreFlow accommodates, but discourages, patches to previously releases. These should be reserved for critical bug fixes for customers unable to upgrade for one reason or another. If you find that your process requires regular patches for multiple bugs on multiple versions, this is NOT the flow for you. 

AcreFlow is NOT designed for parallel development of multiple versions. If you need have 2.0.0 and 3.0.0 and need to release 2.1.0 and 3.1.0, and then 2.2.0 and 3.2.0, etc., this flow is NOT for you.  

### Avoid Long-lived Feature Branches
All branches should be as short-lived as possible. However, from time to time, you may have a feature branch that takes a relatively long time to complete. To avoid the potential of one, big, complex rebase when the feature is complete, you should squash and rebase regularly before merging to the master.     

### Avoid Conflict
If you regularly have lots of conflicts when you rebase, you are doing it wrong. Keep your team small. Keep your functions small. Divide features into the smallest useful unit. Have clearly defined responsibilities. Comunicate with your team members; if you are going to refactor dozens of functions across areas where other people commonly work, let them know and do it over the weekend or when they are on vacation.
