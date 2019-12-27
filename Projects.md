### Project Namespace Structure

The Acre project namespace may be structured anyway you like. However, following certain conventions allows AcreTools to do a lot for you. Generally, at a minimum, you should create at least one level of namespaces if just to separate tests from main code. Thus even the simplest utility project would have something like `Main` and `Tests` in the project root. 

By convention, AcreTools recognizes some addtional specific namespaces:

**UCMD**:  If your project is a User Command, then the project root space `UCMD` defines the `List`, `Help`, and `Run` functions. There may be additional support functions in here as well. 

The /dist folder contains the results of doing a build. It should have an entry in the .gtignore file. This folder is entirely deleted and recreated by `ReleaseNewVersion` and `Build` commands. It will look like:
~~~
/dist/Package
/dist/Application
/dist/ReleaseNotes
/dist/ReleaseArtifacts
~~~

