AcreTools supports additional parameters in the acre project configuration file:

1. **Dependencies**: An array of objects, where each object contains:

   * **group**: The group that the project belongs to. Generally the GitHub account.
 
   * **name**: The name of the project. Generally the GitHub repository name,

   * **version**: the version of the project. (e.g., "1.2.3"

   * **projectSpace**: the fully qualified namespace path of the the project. 
This defaults to `#.[group].[name]_[major].[minor].[patch].` For example: `#.CarlisleGroup.Rumba_1_2_3`  
   
   * **alias**: The name by which the API is referenced in the parent project.  This defaults to `[name]`

   * **inject**: May be "none", "root", or "all" where _none_ indicates that no reference to the API is provided, "root" "indicates that a reference should be provided in the project root only, and "all" indicates that a reference should be provided in the root space and every subspace of the parent project.

1. **API**:  The namespace or names-space returning function that defines the project's API. It is the entry point for any parent application. If it is a namespace, then this space is the API. If it is a function name, then it must return a namespace.  If empty or undefined, then the project space is the API.  

1. **DevelopementSpaces** A list of top level namespaces that are not needed for packages.

1. **onRelease**: A callback function that is executed by the ReleaseNewVersion function. This function usually builds additional release artifacts, and places them under /dist/ReleaseArtifacts

1. **onApplicationStartup**: A callback function assigned to ⎕LX in the application workspace. 

1. **version**:  The version number. This parameter is set automatically by the ReleaseNewVersion function. It should not be manually modified.

1. **dyalogVersion**:  The minimum Dyalog version required for the Project.  



