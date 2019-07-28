## About

AcreTools is a collection of User Commands for working with Acre projects and Git (and GitHub).

AcreTools defines a **package** and an **application**, building on the concept of a **project** which is defined by Acre. A package is a versioned release of the project. It is simply a stripped down version of the project, with development code and assets removed. An **application** is a collection of packages (one primary package and a set of zero or more dependent packages), where the source code is in a single workspace.

AcreTools also, and perhaps most importantly, defines and implements **AcreFlow** a very simple Git workflow. AcreFlow is specifically designed for small APL development teams. AcreFlow provides "one-click" releases, handling release notes, generation of all release artifacts, the drafting of a GitHub release, and uploading all assets to GitHub.

In addition, AcreTools has built in support for applications (like AcreTools!) that are themselves User Commands. 

## Installation
Download the [latest version](https://github.com/the-carlisle-group/AcreTools/releases/latest) `AcreTools-Application-[x.y.z].zip` from the releases tab. This contains the user command file `AcreTools.dyalog` and a supporting folder named `AcreTools`.  TO install, simply copy these two items to an appropriate location. This file and folder must be placed where your Dyalog session looks for user command files (or you can place it anywhere and change your configuration settings accordingly). The easiest thing to do is to place this file and folder in:

~~~
c:/users/[username]/Documents/MyUCMDs
~~~

which should already be in the search path in your Dyalog session. Restart APL and you should see the AcreTools commands. If not, verify the user command configuration settings are pointing to the proper location.

To update an existing installation, simply overwrite the existing file and folder. You may need to run ]Ureset from the Dyalog session to see new commands.

## Installation Dependencies

AcreTools assumes you have a GitHub account and that you have a git client installed that knows your username and password.
 
 