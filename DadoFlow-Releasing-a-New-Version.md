To release a new version, run the **ReleaseNewVersion** function with a right argument specifying how the version should be incremented:   

~~~
  ReleaseNewVersion 'patch'
~~~

The right argument may be 'major', 'minor', or 'patch' or specific version number. You can also provide an empty argument, which will default to 'patch'. Providing a specific version number is useful when porting legacy applications - to start them off at a specific point, and may be used to increment the version more by more than one unit.

This function will:

1. Pull master from GitHub
1. Create a release branch
1. Increment the version
1. Commit changes
1. Generate release notes based on commit messages
1. Build the package
1. Build the application
1. Run the OnRelease call back specified in the acre config file
1. Merge the the release branch into the master
1. Delete the release branch
1. Tag the version
1. Push to GitHub
1. Draft a new GitHub release with release notes
1. Upload all release artifacts






