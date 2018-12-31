To patch an old version, first create a new version branch from the existing version tag:

~~~
      NewVersionBranch 'x.y.z'
~~~

Version x.y.z. must already exist. The patched version will be x.y.z+1, and must not already exist. Do whatever work necessary to implement the change, and commit the changes:

~~~
      Commit ''
~~~

(Note that these changes will NOT be merged into the master.) 

Then run **ReleaseOldPatch**

~~~
      ReleaseOldBranch ''
~~~ 

This function will:

1. Squash all new commits on the branch
1. Build the package, application, and any other release artifacts
1. Tag the commit 
1. Merge into the master using the merge strategy "ours" (**-s ours**)
1. Delete the branch
1. Push to GitHub 



