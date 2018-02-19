The **BuildPackage** function takes a project space as its right argument, and builds a package folder.
The package folder is created under the .acre folder of the project. This is simply a convenience because the .acre folder is already being ignored by Git. If this is a problem, it could easily be moved somewhere else, though we may need to enhance the .gitignore file to ignore it.

BuildPackage should overwrite the package folder entirely if it exists. You should never care if this gets overwritten or deleted, as it is in a temporary location anyway.

The package folder has the same leaf node name as the project folder. For example, the Rumba package folder is c:/.../Rumba/.acre/Rumba.

The left argument to BuildPackage is a latent expression. It defaults to an empty string.

## Creating the Package Workspace
BuildPackage saves the workspace with the specified latent expression, immediately under the package folder, using the same name. Thus, in the case of Rumba is saves c:/.../Rumba/.acre/Rumba/Rumba.dws.

Is is assumed that at the moment of execution of BuildPackage, the current workspace contains all of the Acre projects, open or loaded, that are needed. In simple cases, BuildPackage may be run directly from your primary APL session. However, it is more likely that you will want to run BuildPackage from another process to ensure a clean workspace. Furthermore, you will probably want to cover BuildPackage with a function in order to delete Test namespaces, etc. 

## Additional Folder and Files
Most projects require resources in addition to the APL code, including dlls, images, etc. These files are part of the project folder. Thus, for each project in the package, a project folder is created under the package folder. These folders are populated with a select set of files and folder from the original projects. For example, there is no need to include the APLSource subfolder, or the .acre or .git folders, etc. 


