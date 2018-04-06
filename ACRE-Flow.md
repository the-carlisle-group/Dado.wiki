## A Git Workflow Strategy for Small APL Teams

### Branches
Acre Flow defines 3 types of branches: **master**, **feature**, and **release**.

The **master** branch lives in perpetuity and contains the current release plus any unreleased commits. It is always deployable. Every commit to the master must leave the master in a stable state, with all tests passing.  Every commit to the master must have a useful commit message, that will (or may) end up in the release notes. There is only one master branch, and its name is master.

**Feature** branches are short-lived and are used for bugs, minor enhancements and major features, in short, all development. They are works in progress. A feature branch is named for its purpose. There can be many commits to a feature branch and there is no requirement that the commit message is meaningful or useful. These commits will be _squashed_ when merged to the master. When the feature is complete, the branch is merged into the master and subsequently deleted.

**Release** branches are long-lived, living as long as the release is supported. Release branches are named after the major and minor version number. For example v1.0, v1.2, and v2.0. 

### Managing Releases
The master is always deployable; at any time we may create a release from the master. It is arbitray if we cut a release after 1 or 10 commits. The commit messages since the last release are a default set of release notes. When we cut a release, we are releasing the version that is specified in the acreconfig file. The master should be tagged, marking the release.

Once a release is cut and tagged, we MUST increment the version in the acreconfig file of the master branch. The vast majority of the time, we only increase the patch number, going say from 1.0.8 to 1.0.9. In this case we increment the version number in the acreconfig file and commit to the master. 

From time to time, however, we may decide to increase the minor or major version number. In this case, _before_ incrementing the version in the master, we may create a release branch named for the current release. Once this branch is created, we may increment the version number in the master branch and commit. Note that we not required to create the release branch at this point; it may be done at any time in the future by branching at the appropriate release tag.

### Fixing Bugs
  



### Example Timeline
Consider a new project. It has no features and no code. In the acreconfig file, the version is 0.0.0. 
We add feature1 and some tests. All tests pass. We commit the code, and release version 0.0.0. We immediately update the version number in the master to 0.0.1.  

We now want to work on feature2, so we create a branch "feature2', write some code, add the tests, run the tests. All good, so we merge to master, and cut release 0.0.1, and immediately update the version in the master to 0.0.2. 

~~~
Master 
v0.0.0   
  | ---> Branch feature A
  |             |
  | <--merge----|
v0.0.1
  | ---> Branch feature B
  |             |
  | <--merge----|
v0.0.2 
  | ------------------------------------------>  Branch v0.0 
v1.0.0                                                  |
  | ---> Branch feature C
  |             |
  | <--merge----|
v1.0.1
  | ---> Branch feature D
  |             |
  | <--merge----|
v1.0.2
  | ---> Branch feature E
  |             |
  | <--merge----|
v1.0.3 ----------------------------------------------------------> Branch v1.0
  |                                                                     |
v2.0.0   
   | -----------------> Branch feature F
   |                         |
   | ---> Branch feature G   | 
   |             |           |   
   | <--merge----|           |
   |                         |
   | ---- refresh-------->   |
   |                         |
   | <-------merge-----------|
v2.0.1
   | 


| <--merge----|
  

  


~~~








