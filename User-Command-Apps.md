To make an application a Dyalog User Command application, simply implement three functions in the root space of the primary project:

~~~
UserCommandList
UserCommandHelp
UserCommandRun
~~~

The arguments and results of these functions are defined by, respectively, the `List`, `Help` and `Run` functions of the Dyalog User Command framework. (The only exception is that while `List` is a niladic function, `UserCommandList` is monadic. See the [Dyalog User Command documentation](http://docs.dyalog.com/17.0/User%20Commands%20User%20Guide.pdf) for details. 

AcreTools itself is a user command, so its implementation of these three functions may be used as a guide: 

~~~
      ]aCRETOOLS.sourcecode 'UserCommandList'
 UserCommandList←{                                                            
     c←⊂'AddToGitHub' 'Add project to GitHUb'                                 
     c,←⊂'Commit' 'Commit changes to feature branch'                          
     c,←⊂'CheckOut' 'Checkout a branch'                                       
     c,←⊂'NewFeatureBranch' 'Create a new feature branch'                     
     c,←⊂'MergeFeatureBranch' 'Merge feature branch into master branch'       
     . . . snip . . .            
     c,←⊂'ShowProjects' 'Show projects'                                       
     c,←⊂'ShowTags' 'Show tags'                                               
     c,←⊂'Version' 'Show version'                                             
     z←{⎕NS''}¨⍳≢c                                                            
     z.(Group Parse)←⊂'acretools' ''                                          
     z.(Name Desc)←c                                                          
     z                                                                        
 }      

      ]aCRETOOLS.sourcecode UserCommandHelp
 UserCommandHelp←{                   
     'No help available at this time'
 }                                   
 
     ]aCRETOOLS.sourcecode UserCommandRun
 UserCommandRun←{   
     c a←⍵          
     q←''''∧.=2↑¯1⌽a
     (⍎c)(-q)↓q↓a   
 }                  
 ~~~

There is no need to implement a .dyalog user command file. This is done for you when AcreTools builds the application.  The compressed application release artifact will contain both the application folder and .dyalog user command file of the same name. To install the user command these two items are simply copied into a folder specified in the user command configuration settings, usually `c:\users\[username]\Documents\MyUCMDs`. That is all there is to it.                                                                   
   