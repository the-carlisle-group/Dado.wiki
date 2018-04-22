## A Git Workflow Strategy for Small APL Teams

### Branches
Acre Flow defines 3 types of branches: **master**, **feature**, and **release**.

The **master** branch lives in perpetuity and contains the current release plus any unreleased commits. It is always deployable. Every commit to the master must leave the master in a stable state, with all tests passing.  Every commit to the master must have a useful commit message, that will (or may) end up in the release notes. There is only one master branch, and its name is master. Locally the master is a tracking branch; that is, it exists on the remote as well.

**Feature** branches are short-lived and are used for bugs, minor enhancements and major features, in short, all development. They are works in progress. A feature branch is generally named for its purpose, but the name is not important across developers. There can be many commits to a feature branch and there is no requirement that the commit message is meaningful or useful. These commits will be _squashed_ when merged to the master. When the feature is complete, the branch is merged into the master and subsequently deleted. Feature branches should be as short-lived as possible.   

**Release** branches are long-lived, living as long as the release is supported. Release branches are named after the major and minor version number. For example v1.0, v1.2, and v2.0. Release branches are tracking branches.

## Routine Work Flow 

### Summary:

1. Pull master from remote, ensuring master is up to date using **PullMaster**.  
1. Create a new feature branch based on master using **NewBranch**.
1. Do some work on feature branch, run tests, and commit using **Commit**. Repeat until feature is complete.
1. Pull master from server again, updating the local master and merging into feature branch, using
   **UpdateFromMaster**. Resolve any merge conflicts and commit to feature branch. Rerun tests;
   go back one step if necessary.
1. Merge to master, squashing, using **MergeToMaster**, providing a new, single, meaningful commit message. 
1. Push to server using **PushMaster**.
1. Delete feature branch with **DeleteBranch**.



### Detailed Flow

1. **Pull Master from Remote.**
 Use the **PullMaster** function to fetch and merge. This must be done when you are on the master branch. This fetches and merges the master. In the normal course of events, this should be a fast-forward merge. There should be no merge conflicts. On a one-man team, this step is often unnecessary, but it can't hurt. 

1. **Create a New Feature Branch.**
 Create a new branch using **NewBranch** to work on a feature, bug, or enhancement, or just to experiment. Generally the branch should be named for the bug or enhancement, but the name of this branch is not particularly important. The branch is private and will be deleted soon. Often you may not know exactly what work you are going to do -- in this case I just call it 'dev' or 'wip'. 

1. **Work, Test, Commit, and Repeat.**
 Creating a new branch makes the new branch the current branch, so now you are ready to make changes, run your tests, and commit. Use the **Commit** function to commit often. There is no need to craft a meaningful commit message - the Commit function accepts an empty string. There is no need that your tests need to pass on each commit. Always Commit before working on another branch or doing some other operation. Leave your working directory clean. At some point the feature is complete. At this point, your tests MUST pass. You still don't need a meaningful commit message - this comes later.   

1. **Update Branch from Master.**
 Our feature branch is complete, and we want to merge it to the master. However, we want to first make sure that the master is up-to-date, using **UpdateFromMaster**. This function fetches and merges the master from the origin. It must be a fast-forward merge. Then, it merges the master into the current feature branch. There may be conflicts. Resolve conflicts and commit. This is the only place where conflicts should occur.

1. **Merge Branch back in to Master**
 Now we a ready to merge the feature branch into the master branch using **MergeToMaster**. This function assumes we are currently in the feature branch. It checks out the master branch and does a squash commit, placing one new commit with all of the changes onto the master.

1. **Push to Origin**
 The master is now ready to be pushed to the origin, using PushMaster. As long as one else has pushed since step 4, this go smoothly. If the push is rejected, delete the commit we just made and the local master, using **RollBackMaster** and go back to step 4.

1. **Delete the Feature Branch** 
 When we have successfully pushed to the origin, we may delete the feature branch using **DeleteBranch**. 

### Managing Releases
The master is always deployable; at any time we may create a release from the master. It is arbitray if we cut a release after 1 or 10 commits. The commit messages since the last release are a default set of release notes. When we cut a release, we are releasing the version that is specified in the acreconfig file. The master should be tagged, marking the release.

Once a release is cut and tagged, we MUST increment the version in the acreconfig file of the master branch. The vast majority of the time, we only increase the patch number, going say from 1.0.8 to 1.0.9. In this case we increment the version number in the acreconfig file and commit to the master. 

From time to time, however, we may decide to increase the minor or major version number. In this case, _before_ incrementing the version in the master, we may create a release branch named for the current release. Once this branch is created, we may increment the version number in the master branch and commit. Note that we not required to create the release branch at this point; it may be done at any time in the future by branching at the appropriate release tag.

  