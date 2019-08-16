AcreTools supports additional parameters in the acre project configuration file:

1. **Dependencies**: A list of dependent projects. (This is same as the original Acre `Open` parameter, which is deprecated).

1. **Aliases**: A list of names that corresponds to `Dependencies`, by which the API of each dependent project may be accessed in the parent project. If a name is empty then alias defaults to the dependent project name.

1. **AliasTypes**: A list of codes, 0 1 2, that corresponds to Dependencies and Aliases where 0 indicates no references provided, 1 indicates a single reference in the root of the parent project is provided, and 2 indicates a reference in the root and every subspace is provided.

1. **API**:  The namespace or names-space returning function that defines the project's API. It is the entry point for any parent application. If it is a namespace, then this space is the API. If it is a function name, then it must return a namespace.  If empty or undefined, then the project space is the API.  

1. **DevelopementSpaces** A list of top level namespaces that are not needed for packages.

1. **OnRelease**: A callback function that is executed by the ReleaseNewVersion function. This function usually builds additional release artifacts, and places them under /dist/ReleaseArtifacts

1. **OnApplicationStartup**: A callback function assigned to ⎕LX in the application workspace. 

1. **Version**:  The version number. This parameter is set automatically by the ReleaseNewVersion function. It should not be manually modified.

1. **GitHubAccount** The GitHub owner, used when creating releases and uploading assets on GitHub.



