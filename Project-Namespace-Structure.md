The Acre project namespace may be structured anyway you like. However, following certain conventions allows AcreTools to do a lot for you.

## The API Space
The project root space `API` defines your project's (or application's) API. 
It generally has very slim cover functions that make calls into other spaces. 
Avoid putting anything in here other than functions you want to expose, 
as this will clutter up the Dyalog APL autocomplete and obscure your API.

AcreTools provides a reference to this API space in various convenient locations depending on
the type of application.  If your project is a User Command application,
then AcreTools provides a reference to the API space under `⎕SE`, using your application name.
If your application is embed in another application, then there will be a reference in the root (#) or even in each namespace of the parent application.

## UCMD Space
If your project is a User Command, then the project root space `UCMD` defines the `List`, `Help`, and `Run` functions. There may be additional support functions in here as well. 
