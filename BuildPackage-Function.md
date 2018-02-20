~~~
Z ← BuildPackage X
~~~

X is a project space or project folder. Z is O.

The **BuildPackage** function takes a project space as its right argument, and builds a package folder.
The package folder is created under the **dist** folder of the project, which should be listed in the .gitignore file.

It does this in a separate process using the **RunInProcess** function.

BuildPackage completely overwrites the package folder if it exists. You should never care if this gets overwritten or deleted, as it is in a temporary location anyway.

The package folder has the same leaf node name as the project folder. For example, the Rumba package folder is 
~~~
c:/.../Rumba/dist/Rumba
~~~


