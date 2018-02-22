A package is the vehicle for distributing your project to other APL programmers (or to yourself), so they can use and embed it in their packages or applications. A package is a stripped down version of the project, with all unnecessary code and files removed, and the source code pre-fixed in a workspace, rather than provided in folders and text files. 

A programmer uses a package by running the LoadPackage function on the package folder. 

## Package Configuration Parameters

In order to build a package from a project, we need to know what APL code and what resources are needed for runtime. Thus we need two parameters in the **acreconfig.txt** file: 

The **RuntimeFolders** parameter specifies a list of one or more top-level files or folders in the project folder that should be included in the package. If blank or not defined, no files or folders are included.

The **RuntimeSpaces** parameter specifies a list of one or more top-level namespaces that should be included in the package. In practice, all namespaces not listed here are removed in the package. This means that all other items in the project root like functions, variables, etc., are included. If blank or not defined, no namespaces are included. 



 
