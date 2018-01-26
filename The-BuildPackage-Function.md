The **BuildPackage** function takes a project space as its argument, and builds a package folder.
The package folder is created under the .acre folder of the project. This is simply a convenience because the .acre folder is already being ignored by Git. If this is a problem, it could easily be moved somewhere else, though we may need to enhance the .gitignore file to ignore it.

BuildPackage should overwrite the package folder entirely if it exists.



