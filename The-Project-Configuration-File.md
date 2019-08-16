AcreTools supports additional parameters in the acre project configuration file:

1. **Dependencies**: A list of dependent projects. (This is same as the `Open` parameter, which is deprecated)

1. **Aliases**

1. **API**: This may be a reference to a namespace or a function. If it is a namespace, than that namespace  
If empty, undefined, or in case of any error, then the project space is the API space.  

1. **DevelopementSpaces** A list of top level namespaces that are not needed for packages.

1. **OnRelease**: A callback function that is executed by the ReleaseNewVersion function. This function usually builds additional release artifacts, and places them under /dist/ReleaseArtifacts

1. **OnApplicationStartup**: A callback function assigned to ⎕LX in the application workspace. 

1. **Version**:  The version number. This parameter is set automatically by the ReleaseNewVersion function. It should not be manually modified.

1. **GitHubAccount** The GitHub owner, used when creating releases and uploading assets on GitHub.



