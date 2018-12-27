A package is the vehicle for distributing your project to other APL programmers (or to yourself), so they can use and embed it in their packages or applications. A package is a stripped down version of the project, with all unnecessary code and files removed. Other than this, a package is virtually identical to a project. 

## Package vs Project
A project is used if you want to be able to modify the code, run tests, build a package, etc. If you want to just use the project, then a package will do. 

## Package Configuration Parameters

In order to build a package from a project, we need to know what APL code is needed for runtime. This is done by configuration (not convention). Thus we need a parameter in the **acreconfig.txt** file: 

The **DevelopmentSpaces** parameter specifies a list of one or more top-level namespaces that are not distributed in the package. 



 
