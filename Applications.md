An application is a collection of one or more packages, delivered in a folder (the **application folder**), with each package's code pre-fixed in a common workspace (the **application workspace**) rather than text files. All API referenes  An application maybe thought of as a "compiled project". An project is compiled using the ]AcreTools.Build command.

We may build a **versioned** or **non-versioned** instance of the application. The argument to the build command is a version 

All API references are set in the workspace.

One of the packages in the collection is considered the primary package, and the rest are dependent packages. There may be zero dependent packages. 

Normally the name of the application is the same as the name of the primary package. 

Consider the FlipDBDesktop application:

~~~ 
\FlipDBDesktop
\FlipDBDesktop\FlipDBDesktop.dws
\FlipDBDesktop\FlipDBDesktop
\FlipDBDesktop\FlipDB
\FlipDBDesktop\Rumba
\FlipDBDesktop\MarkAPL
\FlipDBDesktop\DFNS
~~~

The application folder is /FlipDBDesktop, which contains the workspace FlipDBDesktop.dws. This workspace contains all of the code for all of the packages. Each package is in a subfolder. When a package is included in an application, its APLSource folder is not needed or provided, as the code is already in the .dws file.

There is nothing more to an application folder. 

By itself, it is only useful to programmers or users with Dyalog APL; they can open the application workspace and use the application interactively. They might be presented with a GUI or just some notes in the session. In addition they might use the application in their own application. 

Alternatively, the application folder is used by some additional install routine, in a runtime environment to deliver an end user Windows application, for example.

An installed Windows application, for example, might look like this:

~~~
c:\ProgramFiles\CarlisleGroup\FlipDB Desktop\FlipDBDesktop\FlipDBDesktop.dws
                                            \   "         \FlipDBDesktop
                                            \   "         \FlipDB
                                            \   "         \Rumba
                                            \   "         \MarkAPL
                                            \   "         \DFNS
                                            \System\dyalogrt.exe
                                            \System\bridge150-64_unicode.dll

~~~

In this case, the FlipDBDesktop folder is the Acre application folder. This structure is defined by Acre. The surrounding enviroment, the dyalog system files, all of this is outside the scope of Acre packages and and Acre application. (Note that storing, managing and tracking all the functions and files that create a windows app, for example, are just code and files handled by Acre and Git or your SCM of choice in the normal course. It is simply that Acre does not dictate the structure of anything except the FlipDBDesktop application folder.)


## Application Configuration Parameters

The **OnApplicationStartup** parameter is an expression that is executed on loading the application workspace. 