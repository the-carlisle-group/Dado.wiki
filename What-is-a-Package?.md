A package is the vehicle for distributing your project to other APL programmers (or to yourself), so they can use and embed it in their packages or applications. A package is a stripped down version of the project, with all unnecessary code and files removed, and the source code pre-fixed in a workspace, rather than provided in folders and text files. 

A programmer uses a package by running the LoadPackage function on the package folder.

## Package vs Project
A project is used if you want to be able to modify the code, run tests, build a package, etc. If you want to just use the project, then a package will do. 

The Acre OpenProject command should open a package as well as project, though of course Acre is not monitoring the package in any way. It simply establishes the code in the workspace.
 

## Package Configuration Parameters

In order to build a package from a project, we need to know what APL code and what resources are needed for runtime. Thus we need two parameters in the **acreconfig.txt** file: 

The **RuntimeFolders** parameter specifies a list of one or more top-level files or folders in the project folder that should be included in the package. If blank or not defined, no files or folders are included.

The **RuntimeSpaces** parameter specifies a list of one or more top-level namespaces that should be included in the package. In practice, all namespaces not listed here are removed in the package. This means that all other items in the project root like functions, variables, etc., are included. If blank or not defined, no namespaces are included. 



 
