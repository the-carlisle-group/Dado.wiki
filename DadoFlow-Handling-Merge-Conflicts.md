When a feature branch is created, it is *based* on the master branch at that moment. If any commits are applied to the master after the feature branch is created, and before merging the feature branch, then MergeFeatureBranch will fail with a ***not rebased to master*** message. This is because MergeFeatureBranch insists on a fast-forward merge. When this happens, run the **RebaseFeatureBranch** function:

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

~~~
First, rewinding head to replay your work on top of it...                        
Applying: Save point                                                             
Using index info to reconstruct a base tree...                                   
M       #.TP1.Feature7                                                           
M       #.TP1.Feature8                                                           
Falling back to patching base and 3-way merge...                                 
Auto-merging #.TP1.Feature8                                                      
CONFLICT (content): Merge conflict in #.TP1.Feature8                             
Auto-merging #.TP1.Feature7                                                      
CONFLICT (content): Merge conflict in #.TP1.Feature7                             
Patch failed at 0001 Save point                                                  
The copy of the patch that failed is found in: .git/rebase-apply/patch           
                                                                                 
Resolve all conflicts manually, mark them as resolved with                       
"git add/rm <conflicted_files>", then run "git rebase --continue".               
You can instead skip this commit: run "git rebase --skip".                       
To abort and get back to the state before "git rebase", run "git rebase --abort".
                                                                                 
error: Failed to merge in the changes.                                           
Manually merge, then run RebaseContinue
~~~

This lists the workpace items (and/or files) that need to be resolved. Simply edit each item and resolve the conflict. Then run **RebaseContinue**:
~~~
      RebaseContinue ''
~~~   

You are now ready to run your tests and attempt MergeFeatureBranch again.

There is no need to wait until MergeFeatureBranch fails in order to rebase. At any time on the feature branch you may run RebaseFeatureBranch, and it is a good practice to do this regularly if your feature branch is long-lived, and you or others are commiting work to the master in the meantime.
