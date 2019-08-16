AcreTools supports additional parameters in the acre project configuration file:



1. **Dependencies**: A list of dependent projects. (This is same as the `Open` parameter, which is deprecated)
 
1. **DevelopementSpaces** A list of top level namespaces that are not needed for packages.

1. **OnRelease**: A callback function that is executed by the ReleaseNewVersion function. This function usually builds additional release artifacts, and places them under /dist/ReleaseArtifacts

1. **ApplicationStartup**: A callback function assigned to ⎕LX in the application workspace. 

1. **Version**:  The version number. This parameter is set automatically by the ReleaseNewVersion function. It should not be manually modified.

1. **GitHubAccount** The GitHub owner, used when creating releases and uploading assets on GitHub.



