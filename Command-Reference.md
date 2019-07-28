Most AcreTools commands operate on the **current** project. The current project is determined by the current namespace in the session when calling the command. The current namespace may be the root of the project or any subspace of the project.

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

`]AcreTools.AddToGitHub URL`

Enhances the current project into a Git repository and imports it into the new, empty GitHub repository at the URL. 

## CheckOut

`]AcreTools.CheckOut branch`

Checks out a branch. 

## Commit

`]AcreTools.Commit [message]`

Commits changes on the current branch. The vast majority of the time this branch will be a feature branch, and there is no need to provide a message. All commits on a feature branch are squashed and the messages discarded when merging. If on the master branch, a message is required.

## NewFeatureBranch 

`]AcreTools.NewFeatureBranch name`

Create and switch to a new feature branch. 

## MergeFeatureBranch

`]AcreTools.MergeFeatureBranch message`

Merges feature branch into master, and then deletes it. Choose the message carefully, as it will become a release note. You may prepend the message with a tilde (~) to omit the message from the release notes.

## ReleaseNewVersion

`]AcreTools.ReleaseNewVersion [major|minor|patch]`

Releases a new version. The argument may be omitted and will default to `patch`. This command bumps up the version number (major, minor, or patch, depending on the argument) commits and tags the release, builds the package and application, builds any additional application specific artifacts, generates release notes, creates a new release on GitHub and uploads all the release artifacts.

## RebaseFeatureBranch

`]AcreTools.RebaseFeatureBranch`

Rebases a feature branch to the master branch.

## RebaseContinue

`]AcreTools.RebaseContinue`

Completes the rebase after resolving merge conflicts.

## RunGitCommand

`]AcreTools.RunGitCommand command`

Runs any arbitrary Git command on the current project.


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
