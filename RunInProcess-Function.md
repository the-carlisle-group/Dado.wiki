~~~
      Z ← P RunInprocess F [X]   
~~~

P is a string specifying a fully qualified project folder, or a project space. 
F is a string specifying the fully qualified path of a function in project P or in any dependent project of P. 
F must be a dyadic function that returns 1 or 0. If 0, the APL session is shutdown after the function runs.
If 1, the APL session is left up and running. Z is O.

X is an optional string to be provided as the right argument to F. The left argument provided to F is the project space for P. 

The **RunInProcess** function starts up a new APL process, loads one or more projects, and executes a specified function.
This functionality is useful for a variety of problems. When we want to create a package, for example, which requires a saved workspace, it is important that this is done in a controlled way, and the no flotsam or jetsam is hanging around in the current workspace. In addition, when running automated tests, especially client/server tests, it is useful to be able to spin up a bunch of APL processes.

