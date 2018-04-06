## A Git Workflow Strategy for Small APL Teams

### Branches
Acre Flow defines 3 types of branches: **master**, **feature**, and release**.

The **master** branch lives in perpetuity and contains the current release plus any unreleased commits. It is always deployable. Every commit to the master must leave the master in a stable state, with all tests passing.  Every commit to the master must have a useful commit message, that will (or may) end up in the release notes. There is only one master branch, and its name is master.

**Feature** branches are short-lived and are used for bugs, minor enhancements and major features, in short, all development. They are works in progress.A feature branch is named for its purpose. There can be many commits to a feature branch and there is no requirement that the commit message is meaningful or useful. These commits will be _squashed_ when merged to the master. When the feature is complete, the branch is merged into the master and subsequently deleted.

**Release** branches are long-lived, living as long as the release is supported. Release branches are named after the major and minor version number. For example v1.0, v1.2, and v2.0. 

