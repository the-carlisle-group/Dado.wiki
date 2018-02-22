~~~
Z ← BuildApplication X
~~~

X is a project space or project folder. Z is 0.

The BuildApplication function builds an application folder. The application folder is created under the **dist/Application** of the project. 

It does this in a separate process using the RunInProcess function.

BuildApplication completely overwrites the application folder if it exists.

The application folder has the same leaf node name as the project folder. For example, the FlipDB application folder is:

~~~
c:/.../FlipDB/dist/Application/FlipDB
~~~    