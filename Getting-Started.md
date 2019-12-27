### 1. Create a Project
Create a namespace and throw in a function or two, or leave it empty), or use an existing namespace with some existing code), and create a new project by specifying a new project folder and the namespace:  

~~~
      ]AcreTools.CreateProject c:\APLProjects\PaulMansour\MyProject  #.MyProject
~~~

This new project is a local Git repository. The CreateProject method will create as much of the path as necessary for you.

> Note: You must create and open projects using AcreTools rather than Acre.  

We must now create an empty remote repository on GitHub and push the local repository up to GitHub. 

### 2. Create a Bare (empty) Remote Repository on GitHub
Go to GitHub and create a new repository. Use the same name for the repository as your Acre project. Decide if it should be public or private. Do NOT add a .gitIgnore file or any license files (you may add these later). There must be no commits in this repository at this stage. Note the URL of your new repository. It will look something like:

~~~
https://github.com/PaulMansour/MyProject.git
~~~

### 3. Tell the Local Repository about the Remote Repository

Use the `AddRemote` command to let the local repository know about the remote repository. This command takes the URL noted above as an argument:

>  Make sure you are in the project namespace or any subspace of the project before running the command. All AcreTools commands that are project specific take the current namespace as an implicit input. The current namespace implies the project. 

~~~
      ]ACRETOOLS.AddRemote https://github.com/PaulMansour/MyProject.git
~~~

That's it. Now you are ready to add features, put out releases, and manage your project.
 