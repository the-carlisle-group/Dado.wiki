A package is the vehicle for distributing your project to other APL programmers (or to yourself), so they can use and embed it in their packages or applications. A package is a stripped down version of the project, with all unnecessary code and files removed. Other than this, a package is virtually identical to a project. 

## Package vs Project
A project is used if you want to be able to modify the code, run tests, build a package, etc. If you want to just use the project, then a package will do. 

## Package Configuration Parameters

In order to build a package from a project, we need to know what APL code is needed for runtime. This is done by configuration (not convention). Thus we need a parameter in the **acreconfig.txt** file: 

The **DevelopmentSpaces** parameter specifies a list of one or more top-level namespaces that are not distributed in the package. 

## Package vs Application
In ideal world, with a proper package manager that managed dependencies and versions, if you wanted to use a package, you would just download it, and the package manager would automatically download all the proper versions of the dependent packages. Your application could have multiple versions of packages if necessary, and no duplication of common dependent versions of packages.  

Unfortunately such a world or package manager does not exist. Thus, an AcreTools package does not offer much over a project; if you want to use a package, you must also download and manage the proper versions of its dependent packages. To mitigate this, use an application in your project rather a package. This has certain advantages. The application contains a single workspace with all the dependent package code already fixed. This entire workspace is loaded into a single encapsulated  

 
