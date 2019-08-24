All projects should be stored under a common folder, grouped by company or author. This is effectively grouped by the GitHub account. For example: 

~~~
/APLProjects/CarlisleGroup/FlipDB
/APLProjects/CarlislelGroup/Rumba
/APLProjects/Dyalog/DFNS
/APLProjects/Dyalog/Conga
/APLProjects/APLTeam/MarkAPL
/APLProjects/PhilLast/DateAndTime
~~~

Thus the local folder structure mimics the GitHub URL structure.

In this example, `APLProjects` is the **library folder** and `/APLProjects/CarlisleGroup` is an  **author folder**.  Below an author folder is one or more **project folders**. 

A GitHub **personal access token** should be placed in file named 'GitHubToken.txt' that is located either in an author folder or in the library folder. AcreTools looks first in the author folder and then in library folder when searching for this file.
