AcreTools uses **convention over configuration**.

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



