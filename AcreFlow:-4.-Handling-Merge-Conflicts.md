If any commits were applied to the master after the feature branch was created, then MergeFeatureBranch will fail with a ***not rebased to master*** message. This is because MergeFeatureBranch insists on a fast-forward merge. When this happens, run the **RebaseFeatureBranch** function:

~~~
      RebaseFeatureBranch ''
~~~

If there are no merge conflicts, then RebaseFeatureBranch will return a message something like:

~~~
First, rewinding head to replay your work on top of it...
Applying: Save point                                     
Rebase complete.   
~~~

You may now rerun MergeFeatureBranch and it will work. However, just because there were no merge conflicts, it does not follow that everything is fine. It is entirely possible that your tests will now fail. So you should rerun your tests, which may lead to additional changes.

If there are merge conflicts then RebaseFeatureBranch will return something like:
 
