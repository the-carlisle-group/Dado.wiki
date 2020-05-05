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

The **DependencyReport** command shows the dependencies, the current specified version, a newer version if available, and if there are any unreleased commits: 

~~~
      ]AcreTools.DependencyReport
┌─────────────────────────────────────────────────────┐
│ FlipDBDesktop Dependency Report                     │
├─────────────────────────────────────────────────────┤
│               Specified  New           Unreleased   │
│   Dependency  Version    Version       Commits      │
│  -------------------------------------------------  │
│   *FlipDB     2.0.21     Yes (2.0.22)  Yes (1)      │
│   *Rumba      0.1.6                                 │
│    XL2APL     0.0.13                   ?            │
│   *CashFlow   2.0.5                                 │
├─────────────────────────────────────────────────────┤
│ * Local project (vs remote package)                 │
└─────────────────────────────────────────────────────┘
~~~

For dependend 