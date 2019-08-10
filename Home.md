## About

AcreTools is a collection of User Commands for working with Acre projects and Git (and GitHub).

AcreTools defines a **package** and an **application**, building on the concept of a **project** which is defined by Acre. A package is a versioned release of the project. It is simply a stripped down version of the project, with development code and assets removed. An **application** is a collection of packages (one primary package and a set of zero or more dependent packages), where the source code is in a single workspace.

AcreTools also, and perhaps most importantly, defines and implements **AcreFlow** a very simple Git workflow. AcreFlow is specifically designed for small APL development teams. AcreFlow provides "one-click" releases, handling release notes, generation of all release artifacts, the drafting of a GitHub release, and uploading all assets to GitHub.

In addition, AcreTools has built in support for applications (like AcreTools!) that are themselves User Commands.

And one more thing: AcreTools provides a startup framework for initializing the Dyalog session, and a complete replacement of the Dyalog User Command Framework. 

## Installation
Download the [latest version](https://github.com/the-carlisle-group/AcreTools/releases/latest) `AcreTools-Application-[x.y.z].zip` from the releases tab.    

> Important! Unblock this zip file before extracting by editing the file properties and clicking "unblock"

Create a new folder anywhere of any name (for example c:\AcreToolsStartup) and extract the contents of the zip archive into this new folder. This new folder you just created is called the **AcreTools Startup Folder**.
It should now contain an **install.dws** file, and various other files and folders.

> If you are updating an existing installation, simply copy/paste into the existing folder, overwriting files with the same name.

Open the install.dws workspace and run `Install 0`. This alters your session. You can save the session to make the install permanent. You can also restore your session to the Dyalog defaults by running `Uninstall 0`
 
### Installation Dependencies

AcreTools assumes you have a GitHub account and that you have a git client installed that knows your username and password.
 
## Getting Started
AcreTools assumes some basic knowledge of Acre, and what an Acre project is. See the Acre Desktop wiki for getting started with Acre. AcreTools also assumes you are somewhat familiar with GitHub.

A newly created Acre project knows nothing of Git or GitHub. We must create a repository on GitHub, turn the Acre project into a Git repository, and then push the local repository up to GitHub. 

### 1. Create a Repository on GitHub
Go to GitHub and create a new repository. Use the same name for the repository as your Acre project. Decide if it should be public or private. Feel free to add a ReadMe and/or a Licence file (don't worry, you can add them later too), but DO NOT add a .gitIgnore file. AcreTools will handle the .gitignore file for you.  Note the URL of your new repository. It will look something like:

~~~
https://github.com/PaulMansour/MyTest1.git
~~~

### 2. Push the Project to GitHub

Once we have a GitHub repository, we must turn the Acre project into a local repository and push it up to GitHub using the AddToGitHub command which takes the URL noted above as an argument:

>  Make sure you are in the project namespace or any subspace of the project before running the command. All AcreTools commands that are project specific take the current namespace as an implicit input. The current namespace implies the project. 

~~~
      ]ACRETOOLS.addtogithub https://github.com/PaulMansour/MyTest1.git
~~~

That's it. Now you are ready to add features, put out releases, and manage your project.
 