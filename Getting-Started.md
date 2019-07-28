AcreTools assumes some basic knowledge of Acre, and what an Acre project is. See the Acre Desktop wiki for getting started with Acre. Also it is assumed that you have a GitHub account, are somewhat familiar with GitHub, and have git local client set up.

A newly created Acre project knows nothing of Git or GitHub. We must create a repository on GitHub, turn the Acre project in a Git repository, and then push the local repository up to GitHub. 

## 1. Create a Repository on GitHub
Go to GitHub and create a new repository. Use the same name for the repository as your Acre project. Decide if it should be public or private. Feel free to add a ReadMe and/or a Licence file (don't worry, you can add them later too), but DO NOT add a .gitIgnore file. AcreTools will handle the .gitignore file for you.  Note the URL of your new repository. It will look something like:

~~~
https://github.com/PaulMansour/MyTest1.git
~~~

## 2. Pushing the Project to GitHub

Once we have a GitHub repository, we must turn the Acre project into a local repository and push it up to GitHub using the AddToGitHub command which takes the URL noted above as an argument. (Make sure you are in the project space or any subspace of the project before running the command):

~~~
      ]ACRETOOLS.addtogithub https://github.com/PaulMansour/MyTest1.git
~~~

That's it. Now you are ready to add features, put out releases, and manage your project.

 