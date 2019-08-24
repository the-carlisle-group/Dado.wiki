### Project Namespace Structure

The Acre project namespace may be structured anyway you like. However, following certain conventions allows AcreTools to do a lot for you. Generally, at a minimum, you should create at least one level of namespaces if just to separate tests from main code. Thus even the simplest utility project would have something like `Main` and `Tests` in the project root. 

By convention, AcreTools recognizes some addtional specific namespaces:

**UCMD**:  If your project is a User Command, then the project root space `UCMD` defines the `List`, `Help`, and `Run` functions. There may be additional support functions in here as well. 

### Project Folder Structure

Within a project, files are organized under the Assets folder into two groups, one for files required for runtime, one for files required for development purposes, like testing:  

~~~
/Assets
/Assets/Runtime
/Assets/Development
~~~

AcreTools functions recognize these folders.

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

