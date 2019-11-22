> NB. As of now, October 15th, the wiki is totally out of date with respect to the code.  

> NB. Still out of date Nov 22nd - real work intervenes. Looking to get to this soon.

## About

AcreTools is a collection of User Commands (and also an API accessible via `⎕SE.AcreTools`) for working with Acre projects and Git (and GitHub).

> Why Acre _and_ AcreTools? AcreTools exists as a place to experiment with features related to the user of Acre. At some point, the appropriate functionality will be embedded in one, consistent project.

AcreTools defines a **package** and an **application**, building on the concept of a **project** which is defined by Acre. A **package** is a versioned release of a project, and is nothing more than an appropriately tagged Git commit of the project. An **application** is a collection of packages (one primary package and a set of zero or more dependent packages), where the source code is instantiated in a single workspace, rather than distributed in text files.

AcreTools implements dependency management, and the automatic retrieval of dependent packages, and may thus function as a package management system.  Acre provides a framework for exposing an API for a project, and a technique for cross-project calls into the API that avoids both relative and absolute paths.

AcreTools also defines and implements **AcreFlow** a very simple Git workflow. AcreFlow is specifically designed for small APL development teams. AcreFlow provides "one-click" releases, handling release notes, generation of all release artifacts, the drafting of a GitHub release, and uploading all assets to GitHub.

In addition, AcreTools has built-in support for applications (like AcreTools!) that are themselves User Commands.

