### Feature

~~~
1.  PullMaster ''                         // Pull master from GitHub or origin.
2.  NewFeatureBranch 'my feature name'    // Create a new feature branch to work on. Any name will do.
    < do work>
3.  Commmit ''                            // Commit changes, as often as you want. No message needed.
4.  Squash 'meaningful feature message'   // Squash commits into single commit with meaningful message.
5.  RebaseFeatureBranch ''                // Rebase feature branch, deal with any conflicts
6.  RebaseContinue ''                     // Finish rebase if there were merg conflicts.
7.  MergeFeatureBranch ''                 // Merge feature branch into master.  
~~~

### Release
~~~
1. PullMaster ''
2. NewVersionBranch 'x.y.0'               // Create a new release branch
   <edit version number and...>
   <... anything else that affects source code>
3. TagVersion ''                                          // Squash, make single commit, and tag.  
   <do any build routines>  
4. MergeVersionBranch ''                                  // Merge version branch to master, push to server 
  <Add new version on GitHub to existing tag>
~~~

### Patch
~~~ 
1. NewVersionBranch 'x.y.z'              // Create a new version branch for patch x.y.z+1
   <edit version number in source>
   <fix the bug>
   <run tests>
2. TagVersion ''                                         // Squash, make single commit, and tag.
   <do any build rountines>
3. MergeVersionBranch ''                                 // Merge version brance to master  
   <Add new version on GitHub to existing tag>
~~~
