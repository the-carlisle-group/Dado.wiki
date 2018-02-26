An application is a collection of one or more packages in a folder, called the **application folder**.

One of the packages in the collection is considered the primary package, and the rest are dependent packages.

Note that because an application is defined as a collection of packages, there is no need to track dependencies within an application. That is, in development mode, or when building the application, we need to know the dependencies, loading recursively, by inspecting the configuration files. But once we have the application folder, this is no longer necessary. Each package in the application folder is simply loaded independently on startup. 

Normally the name of the application is the same as the name of the primary package. 

In the application folder is a workspace **{app-name}.dws** that is the entry point of the application. This is a stub or bootstrap workspace. The only code in it is the code needed to load packages. This workspace has a latent expression that loads all of the packages. It then runs the ApplicationStartup expression (the ApplicationStartUp parameter in acreconfig.txt) of the primary package. 

There is nothing more to an application folder. 

By itself, it is only useful to programmers or users with Dyalog APL; they can open the app.dws workspace and use the application. They might be presented with a GUI or just some notes in the session.

Typically, however, the application folder is used by some additional install routine, in a runtime environment.

An installed Windows application, for example, might look like this:

~~~
c:\ProgramFiles\CarlisleGroup\FlipDB Desktop\Packages\app.dws
                                            \   "    \CarlisleGroup\FlipDBDesktop
                                            \   "    \CarlisleGroup\FlipDB
                                            \   "    \CarlisleGroup\Rumba
                                            \   "    \APLTeam\MarkAPL
                                            \   "    \Dyalog\DFNS
                                            \System\dyalogrt.exe
                                            \System\bridge150-64_unicode.dll

~~~

In this case, the Packages folder is the Acre application folder. This structure is defined by Acre. The surrounding enviroment, the dyalog system files, all of this is outside the scope of Acre packages and and Acre application. (Note that storing, managing and tracking all the functions and files that create a windows app, for example, are just code and files handled by Acre and Git or your SCM of choice in the normal course. It is simply that Acre does not dictate the structure of anything except the packages folder.)


## Application Configuration Parameters

The **ApplicationStartup** parameter is an expression that is executed after all the packages have been loaded. 