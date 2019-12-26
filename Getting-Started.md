AcreTools assumes some basic knowledge of Acre, and what an Acre project is. See the Acre Desktop wiki for getting started with Acre. AcreTools also assumes you are somewhat familiar with GitHub.

### 1. Projects, Packages, and Dependencies.
A project is a Git repository. A package is a specific commit of a repository, tagged with a major version number (e.g.  "2.1.3"). By definition, a package has a known, invariable state. A project, however, may be in any state at any time. It can be on any branch, have uncommitted changes, etc. A project declares its dependent packages. Often a project and one or more dependencies are developed in tandem. Thus while dependencies are specified as packages (i.e., a specific version of a project), during development (or in a test build of an application) a dependency may refer to a project (in any state) rather than a package (in a known state).    
  
### 1. Organization
Projects may be placed anywhere on disk. However, if you develop multiple dependent projects at the same time, the primary project and the dependent projects must all be placed in the same folder - that is, they must be siblings. This folder is called the **local projects folder**. This folder is not specified anywhere, it is simply the folder that your project resides in.

All packages are located by AcreTools in a single folder: the **package cache folder**, specified by the AcreTools **PackageCacheFolder** configuration parameter. When AcreTools requires a package, it first looks in the package cache folder. If not there, it looks in the local projects folder for the project and extracts the appropriate package and places it in the PackageCacheFolder. If no local project is found, AcreTools goes to the URL and downloads the package and places it in the package cache folder.      

When opening a project, AcreTools opens the primary project and all dependencies. If a dependent project is found in the local projects folder, AcreTools will open the project. If a dependent project is not found locally, AcreTools retrieves and opens the dependent package. Thus the default position of AcreTools is that if you have a local copy of a dependent project, you are developing the projects in tandem. The -f flag to the OpenProject command will override this behavior and force AcreTools to open all dependencies as packages, ignoring all local projects.  

 


### 1. Create a Project
Create a namespace and throw in a function or two, or leave it empty), or use an existing namespace with some existing code), and create a new project by specifying a new project folder ant the namespace:  

~~~
      ]AcreTools.CreateProject c:\APLProjects\PaulMansour\MyProject  #.MyProject
~~~

The project folder should be under a folder named for your personal or company GitHub account (`c:\APLProjects\PaulMansour\` in the above example), but don't worry about it, you can rename it later. This folder in turn should be under a library folder (e.g., `c:\APLProjects`). The CreateProject method will create as much of the path as necessary for you. Thus all of your projects will be in the same location grouped by GitHub account.  

> Note: You should create and you must open projects using AcreTools rather than Acre.  

A newly created Acre project knows nothing of Git or GitHub. We must now create a repository on GitHub, turn the Acre project into a Git repository, and then push the local repository up to GitHub. 

### 2. Create a Repository on GitHub
Go to GitHub and create a new repository. Use the same name for the repository as your Acre project. Decide if it should be public or private. Feel free to add a ReadMe and/or a Licence file (don't worry, you can add them later too), but DO NOT add a .gitIgnore file. AcreTools will handle the .gitignore file for you.  Note the URL of your new repository. It will look something like:

~~~
https://github.com/PaulMansour/MyProject.git
~~~

### 3. Push the Project to GitHub

Once we have a GitHub repository, we must turn the Acre project into a local repository and push it up to GitHub using the AddToGitHub command which takes the URL noted above as an argument:

>  Make sure you are in the project namespace or any subspace of the project before running the command. All AcreTools commands that are project specific take the current namespace as an implicit input. The current namespace implies the project. 

~~~
      ]ACRETOOLS.addtogithub https://github.com/PaulMansour/MyProject.git
~~~

That's it. Now you are ready to add features, put out releases, and manage your project.
 