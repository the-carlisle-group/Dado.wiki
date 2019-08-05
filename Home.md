## About

AcreTools is a collection of User Commands for working with Acre projects and Git (and GitHub).

AcreTools defines a **package** and an **application**, building on the concept of a **project** which is defined by Acre. A package is a versioned release of the project. It is simply a stripped down version of the project, with development code and assets removed. An **application** is a collection of packages (one primary package and a set of zero or more dependent packages), where the source code is in a single workspace.

AcreTools also, and perhaps most importantly, defines and implements **AcreFlow** a very simple Git workflow. AcreFlow is specifically designed for small APL development teams. AcreFlow provides "one-click" releases, handling release notes, generation of all release artifacts, the drafting of a GitHub release, and uploading all assets to GitHub.

In addition, AcreTools has built in support for applications (like AcreTools!) that are themselves User Commands.

And one more thing: AcreTools provides a startup framework for initializing the Dyalog session. 

## Installation
Download the [latest version](https://github.com/the-carlisle-group/AcreTools/releases/latest) `AcreTools-Application-[x.y.z].zip` from the releases tab. This contains the user command file `AcreTools.dyalog` and a supporting folder named `AcreTools`, which in turn contains an install.dws file.  

> Important! Unblock this zip file before extracting by editing the file properties and clicking "unblock"

To install, simply copy these two items to an appropriate location, and then load the Install.dws and save your session.

> Note: The Install.dws process will simply place a small function in []SE and set it as a callback to the session Create event. By default, Dyalog does not use the Create event. If you are already using the session create event, you may want to re-consider installation. 

This file and folder must be placed where your Dyalog session looks for user command files (or you can place it anywhere and change your configuration settings accordingly). The easiest thing to do is to place this file and folder in:

~~~
c:/users/[username]/Documents/MyUCMDs
~~~

which should already be in the search path in your Dyalog session.

Restart APL and run ]ureset. You should see the AcreTools commands. If not, verify the user command configuration settings are pointing to the proper location.

> Note: AcreTools must be place in the *first* path specified in the user command folder configuration settings. 

To update an existing installation, simply overwrite the existing file and folder. You may need to run ]Ureset from the Dyalog session to see new commands.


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
 