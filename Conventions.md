AcreTools uses **convention over configuration**, where possible, sometimes allowing a little configuration within some convention, to keep things simple.

All projects are stored under a common folder, grouped by company or author. This is effectively grouped by the GitHub account. For example: 

~~~
/Projects/CarlisleGroup/FlipDB
/Projects/CarlislelGroup/Rumba
/Projects/Dyalog/DFNS
/Projects/Dyalog/Conga
/Projects/APLTeam/MarkAPL
/Projects/PhilLast/DateAndTime
~~~

Projects are loaded into a corresponding namespaces. The above projects are loaded as:

~~~
#.CarlisleGroup.FlipDB
#.CarlisleGroup.Rumba
#.Dyalog/DNFS
#.Dyalog/Conga
#.APLTeam/MarkAPL
#.PhilLast/DateAndTime
~~~

Within a project, files are organized under the Assets folder into two groups, one for files required for runtime, one for files required for development purposes, like testing:  

~~~
/Assets
/Assets/Runtime
/Assets/Development
~~~

The BuildPackage and BuildApplication functions recognize these folders.

Of course there may be many other files not required for either runtime or for development, and these may be placed anywhere. Often there are assets that are required to run build processes. It is recommended these be placed in a Build folder under Assets:

~~~
/Assets
/Assets/Runtime
/Assets/Development
/Assets/Build
~~~

However, AcreTools functions do not recognize this folder in any way.

There is an additional class of assets that may be required for runtime or development that should be ignored by Git. These are system generated assets - generally files derived from source code. These should be placed under the following folders:

~~~
/Assets/Runtime/LocallyDerived
/Assets/Development/LocallyDerived
~~~

There should be entries for these folders in the .gitignore file.

The /dist folder contains the results of doing a release. It should have an entry in the .gtignore file. This folder is entirely deleted and recreated by **ReleaseNewVersion**. It will look like:
~~~
/dist/Package
/dist/Application
/dist/ReleaseNotes
/dist/ReleaseArtifacts
~~~


 
