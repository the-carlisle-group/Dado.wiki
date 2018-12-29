To release a new version, run the **ReleaseNewVersion** function with a right argument specifying how the version should be incremented:   

~~~
  ReleaseNewVersion 'patch'
~~~

The right argument may be 'major', 'minor', or 'patch'. You can also provide an empty argument, which will default to 'patch'.

This function will:

1. Pull master from GitHub
1. Create a release branch
1. Increment the version 
1. Generate release notes based on commit messages
1. Commit changes 
1. Build the package
1. Build the application
1. Run the OnRelease call back specified in the acre config file
1. Merge the the release branch into the master
1. Delete the release branch
1. Tag the version
1. Push to GitHub
1. NYI: Draft a new GitHub release with release notes
1. NYI: Upload all release artifacts






