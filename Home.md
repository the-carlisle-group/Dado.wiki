## About

AcreTools is a collection of User Commands (and also an API accessible via `⎕SE`) for working with Acre projects and Git (and GitHub).

AcreTools defines a **package** and an **application**, building on the concept of a **project** which is defined by Acre. A package is a versioned release of the project. It is simply a stripped down version of the project, with development code and assets removed. An **application** is a collection of packages (one primary package and a set of zero or more dependent packages), where the source code is in a single workspace.

AcreTools also, and perhaps most importantly, defines and implements **AcreFlow** a very simple Git workflow. AcreFlow is specifically designed for small APL development teams. AcreFlow provides "one-click" releases, handling release notes, generation of all release artifacts, the drafting of a GitHub release, and uploading all assets to GitHub.

In addition, AcreTools has built in support for applications (like AcreTools!) that are themselves User Commands.

And one more thing: AcreTools provides a startup framework for initializing the Dyalog session, and a complete replacement of the Dyalog User Command Framework. 


