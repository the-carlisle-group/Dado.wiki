~~~
Z ← {Y} BuildPackage X
~~~

X is a project space or project folder. Y is an optional Boolean indicating that development assets should be included. It defaults to zero. Z is O.

The **BuildPackage** function takes a project space as its right argument, and builds a package folder.
The package folder is created under the **dist/Package** folder of the project.

The **dist** should folder be listed in the .gitignore file.

BuildPackage completely overwrites the package folder if it exists.

The package folder has the same leaf node name as the project folder. For example, the Rumba package folder is 
~~~
c:/.../Rumba/dist/Package/Rumba
~~~

If Y is omitted or zero, then under **/Assets**, only the **/Runtime** folder is copied into the package. If Y is 1, then both the **/Runtime** and **/Development** folders are copied.