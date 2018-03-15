~~~
Z ← {Y} BuildApplication X
~~~

X is a project space or project folder. Y is an optional Boolean to indicate that development assets should be included. It defaults to 0. Z is 0.

The BuildApplication function builds an application folder. The application folder is created under the **dist/Application** of the project. 

The **dist** folder should be listed in the .gitignore file.

BuildApplication completely overwrites the application folder if it exists.

The application folder has the same leaf node name as the project folder. For example, the FlipDB application folder is:

~~~
c:/.../FlipDB/dist/Application/FlipDB
~~~    