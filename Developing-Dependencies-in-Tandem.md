_DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT_

# THIS IS A DRAFT

_DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT_

ENHANCEMENT: Do not allow merging to the master or putting out a release unless all the dependencies are packages - otherwise the tests may be running in different state than the final release.

Before merging a feature branch back into the master branch, all tests should be executed and pass. If any test fails, the code is fixed, and the tests re-executed. This is repeated as necessary until all tests pass. It is possible that other feature branches have been merged into the master in the meantime, and that the merge may fail and the feature branch rebased to the master. If this is the case, after rebasing, the tests must be run again. If there is a high probability that rebasing will necessary, the rebase should be done first to avoid running and potentially fixing the tests twice.

By definition, for the primary project, the tests are run on a feature branch that will be fast-forward merged to the master. Furthermore, if there are dependencies that are not developed in tandem, that is all dependen are versioned packages and all of the dependency code will also , be definition, be in the proper state before and after merging to the master.   Thus the tests are run on code that is in the exact same state that the master will be in after the merge. However, this is **not** the case when dependent projects are being developed in tandom.

 If, on the other hand, there are dependencies developed in tandem, then it is very likely that the   

Developing multiple dependent projects simultaneously poses challenges. Typically a new feature is desired in the primary project  **A** which in turn requires an enhancement to the dependent project **B**.  The dependent project B must be enhanced first, and new version released. The primary project must then be updated to the specified version of B. However in practice, we have both of these projects 



If two projects can be combined into one, it. However there are many reasons to have separate repositories. 

Many small and dependent projects. In fact, companies like Google and Facebook use massive monorepos that while making some things easier, make many other things more difficult.       

Before running tests, the primary project should be opened with -f parameter to force dependent packages (in a known state) rather than dependent projects (in an unknown state) to be loaded.   

The **DependencyReport** command displays the versioned state of the dependencies (the states used in a versioned build) and the current state of the dependencies (the states used in a non-versioned build) in the workspace. In this example, the parent project FlipDBDesktop has been opened without the -f parameter, which loads sibling cloned dependencies as projects, not packages:

~~~
      ]AcreTools.DependencyReport
┌────────────────────────────────────────────────────────────────────────────┐
│ FlipDBDesktop Dependency Report                                            │
├────────────────────────────────────────────────────────────────────────────┤
│               Specified  Loaded   Current       New           Unreleased   │
│   Dependency  Version    Version  Branch        Version       Commits      │
│  ------------------------------------------------------------------------  │
│   *FlipDB     2.0.21     2.0.22   !feature/WIP  Yes (2.0.22)  Yes (3)      │
│   *Rumba      0.1.6      ←         master                                  │
│    XL2APL     0.0.13     ←         n/a                        ?            │
│   *CashFlow   2.0.5      ←         master                                  │
├────────────────────────────────────────────────────────────────────────────┤
│ * Locally cloned project (vs package)                                      │
│ ! Uncommitted changes                                                      │
│   Current workspace state is **NOT** safe for testing for release.         │
└────────────────────────────────────────────────────────────────────────────┘    
~~~
For each dependency, the dependency report displays:

* **Dependency:** The name of the dependency, preceded by an asterisk if the dependency is loaded from a local clone of the project rather than a package.
* **Specified Version:** The version that will be used when doing a versioned build of the parent project or releasing a new version of the parent project.
* **Loaded Version:** The version that is currently loaded in the workspace. For a package, this is, by definition, the same as the specified version. For a project, it may be a higher version.
* **Current Branch:** The current branch of the project. For a package it is non-applicable (it is by definition the master). 
* **New Version:** The latest version available, if it differs from the specified version. 
* **Unreleased Commits:** The number of released commits for projects. For packages, this is unknown and not applicable.  

Re-opening the parent project with the -f parameter to force dependencies to be loaded as packages rather than projects yields:

~~~
      ]AcreTools.DependencyReport
┌───────────────────────────────────────────────────────────────────────┐
│ FlipDBDesktop Dependency Report                                       │
├───────────────────────────────────────────────────────────────────────┤
│               Specified  Loaded   Current  New           Unreleased   │
│   Dependency  Version    Version  Branch   Version       Commits      │
│  -------------------------------------------------------------------  │
│    FlipDB     2.0.21     ←         n/a     Yes (2.0.22)  ?            │
│    Rumba      0.1.6      ←         n/a                   ?            │
│    XL2APL     0.0.13     ←         n/a                   ?            │
│    CashFlow   2.0.5      ←         n/a                   ?            │
├───────────────────────────────────────────────────────────────────────┤
│   Current workspace state is safe for testing for release.            │
└───────────────────────────────────────────────────────────────────────┘
~~~


