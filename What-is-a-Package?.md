A package is a folder that contains a workspace containing APL code and ancillary files for the project.


A package is similar to a project. The differences are:

1. A package contains a workspace named APLSource.dws while a project contains a folder APLSource of text files.

2. The code in the package is stripped of all unnecessary items

3. Only folders and files needed runtime are included in a package.   

## New Configuration Parameters

A package is like a stripped down project; it includes only the APL code and ancillary files needed for production or run-time.

In order to build a package from a project, we need to know what APL code and what resources are needed for runtime. Thus we need two parameters in the **acreconfig.txt** file: 

The **RuntimeFolders** parameter specifies a list of one or more top-level files or folders in the project folder that should be included in the package. If blank or not defined, no files or folders are included.

The **RuntimeSpaces** parameter specifies a list of one or more top-level namespaces that should be included in the package. In practice, all namespaces not listed here are removed in the package. This means that all other items in the project root like functions, variables, etc., are included. If blank or not defined, no namespaces are included. 



 
