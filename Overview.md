### Projects, Packages, Dependencies, and Applications

A **project** is a Git repository. A **package** is a versioned release of a project; it is specific commit of a repository, tagged with a version number (e.g.  "2.1.3"). By definition, a package has a known, invariable state. A project, however, may be in any state at any time. It can be on any branch, have uncommitted changes, etc. A project by definition contains every package ever released. Thus if you have local copy of a repository, you have a access to every released package of that repository.

The term **component** is used to mean a *project or a package*.

A project declares its dependencies. Often a project and one or more dependencies are developed in tandem. Thus while dependencies are specified as packages (i.e., a specific version of a project), during development (or in a test build of an application) a dependency may refer to a project (in any state) rather than a package (in a known state).  
 
An **application** is a primary component and all of its dependencies bundled together with the code delivered in a workspace rather than in text files. It may be thought of as a compiled project. An application may be **versioned** or **non-versioned**. If the primary component is a package, then all of its dependencies will be packages, and the application is versioned. If the primary component is a project, then some of its dependencies may be projects, and the application is non-versioned. 
  
Projects may be placed anywhere on disk. However, if you develop projects in tandem, the primary project and the dependent projects must all be placed in the same folder - that is, they must be siblings. This folder is called the **local projects folder**. This folder is not specified anywhere, it is simply the folder that your primary project resides in.

All packages are located by AcreTools in a single folder: the **package cache folder**, specified by the AcreTools **PackageCacheFolder** configuration parameter. When AcreTools requires a package, it first looks in the package cache folder. If not there, it looks in the local projects folder for the project and extracts the appropriate package and places it in the PackageCacheFolder. If no local project is found, AcreTools goes to the URL and downloads the package and places it in the package cache folder.      

When opening a project, AcreTools opens the primary project and all dependencies. If a dependent project is found in the local projects folder, AcreTools will open the project. If a dependent project is not found locally, AcreTools retrieves and opens the dependent package. Thus the default position of AcreTools is that if you have a local copy of a dependent project, you are developing the projects in tandem. The -f flag to the OpenProject command will override this behavior and force AcreTools to open all dependencies as packages, ignoring all local projects.  

