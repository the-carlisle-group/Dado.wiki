AcreTools assumes some basic knowledge of Acre, and what an Acre project is. See the Acre Desktop wiki for getting started with Acre. AcreTools also assumes you are somewhat familiar with GitHub.
  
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
 