AcreTools supports additional parameters in the acre project configuration file:

1. **Dependencies**: An array of objects, where each object contains:

   **group**: 
   **name**:
   **alias**: 
   **inject**: May be "none", "root", or "all" where _none_ indicates that no reference to the API is provided, "root" "indicates that a reference should be provided in the project root only, and "all" indicates that a reference should be provided  

1. **Aliases**: A list of names that corresponds to `Dependencies`, by which the API of each dependent project may be accessed in the parent project. If a name is empty then alias defaults to the dependent project name.

1. **AliasTypes**: A list of codes, 0 1 2, that corresponds to Dependencies and Aliases where 0 indicates that a reference should be provided in the root and every subspace, a 1 indicates that a reference should be provided in the root only, 2 indicates that no reference should be provided at all.

1. **API**:  The namespace or names-space returning function that defines the project's API. It is the entry point for any parent application. If it is a namespace, then this space is the API. If it is a function name, then it must return a namespace.  If empty or undefined, then the project space is the API.  

1. **DevelopementSpaces** A list of top level namespaces that are not needed for packages.

1. **onRelease**: A callback function that is executed by the ReleaseNewVersion function. This function usually builds additional release artifacts, and places them under /dist/ReleaseArtifacts

1. **onApplicationStartup**: A callback function assigned to ⎕LX in the application workspace. 

1. **version**:  The version number. This parameter is set automatically by the ReleaseNewVersion function. It should not be manually modified.

1. **dyalogVersion**:  The minimum Dyalog version required for the Project.  



