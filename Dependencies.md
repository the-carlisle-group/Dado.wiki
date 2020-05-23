A project may declare a dependency in its config file. A dependency is specified by its URL and version. In addition a project space, an alias, and an reference injection type may be specified. 

The **URL** locates the component on the internet and uniquely identifies it. The **Version** specifies the package version. Both of these parameters are required.

The **ProjectSpace** parameter specifies the fully qualified namespace path to instantiate the component. If omitted, this parameter defaults to the ProjectSpace parameter of the project configuration file. If in turn this parameter is not specified in the config file, it is constructed from the URL. For example, if the URL is "http://gitub.com/Dyalog/Dfns" the ProjectSpace will be `#.Dyalog_Dfns` for a project and `#.Dyalog_Dfns_1.2.3` for a package.   

This consuming project is in total control of where the package is instantiated.

If a package is a widely used utility, common to many projects, then to avoid  
   
 
* **Alias**: The name by which the API is referenced in the parent project. This defaults to `[name]`

 * **Inject**: May be "none", "root", or "all" where _none_ indicates that no reference to the API is provided, "root" "indicates that a reference should be provided in the project root only, and "all" indicates that a reference should be provided in the root space and every subspace of the parent project. 


