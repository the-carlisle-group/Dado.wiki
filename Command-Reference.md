Most AcreTools commands operate on a specific project. The project is determined by the current namespace in the session when calling the command. The current namespace may be the root of the project or any subspace of the project.

* [AddToGitHub](#addtogithub)
* [CheckOut](#checkout)
* [Commit](#commit)
* [NewFeatureBranch](#newfeaturebranch)
* [MergeFeatureBranch](#mergefeaturebranch)
* [ReleaseNewVersion](#releasenewversion)
* [RebaseFeatureBranch](#rebasefeaturebranch)
* [RebaseContinue](#rebasecontinue)
* [RunGitCommand](#rungitcommand)
* [Commit](#commit)
* [SourceCode](#sourcecode)
* [Version](#version)

## AddToGitHub

`]AcreTools.AddToGitHub url`

## CheckOut

`]AcreTools.CheckOut branch` 

## Commit

`]AcreTools.Commit [message]`

## NewFeatureBranch 

`]AcreTools.NewFeatureBranch name`

## MergeFeatureBranch

`]AcreTools.MergeFeatureBranch message`

## ReleaseNewVersion

`]AcreTools.ReleaseNewVersion [patch|minor|major]`

## RebaseFeatureBranch

`]AcreTools.RebaseFeatureBranch`

## RebaseContinue

`]AcreTools.RebaseContinue`

## RunGitCommand

`]AcreTools.RunGitCommand command`

## ShowBranches

`]AcreTools.ShowBranches`

## ShowCommit

`]AcreTools.ShowCommit`

## ShowCommits
 
`]AcreTools.ShowCommits`

## ShowCommitsDetail

`]AcreTools.ShowCommitDetail`

## ShowChanges

`]AcreTools.ShowChanges`

## ShowHistory

`]AcreTools.ShowHistory`

## ShowProjects

`]AcreTools.ShowProjects`

## ShowTags

`]AcreTools.ShowTags`

## SourceCode

`]AcreTools.SourceCode command`

Display the source code of the command (or any command sub-function)

~~~
      ]ACRETOOLS.sourcecode Commit
 Commit←{                               
     ⍝ ⍺ ←→ [Project Folder|Space]      
     ⍝ ⍵ ←→ Message                     
     ⍺←0                                
     p←GetProjectFolder ⍺               
     nm←'master'≢p GetCurrentBranch''   
     m←⍵,(nm∧0=≢⍵)/'Save point'         
     _←p RunGitCommand'add --all'       
     ⊃p RunGitCommand'commit -m "',m,'"'
 }                                      
~~~

## Version

`]AcreTools.Version`

Returns the AcreTools version number.

~~~
      ]ACRETOOLS.version
0.0.9
~~~
