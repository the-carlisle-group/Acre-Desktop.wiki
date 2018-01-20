A project has a configuration file in it's root folder.
The file is named **acreconfig.txt**, and it is a simple text file. 
It is part of the project and should be stored in any source code management system.
The file is optional, as is every parameter in it.
Acre creates this file for you when you use the CreateProject command.
If you are creating a project from scratch in the operating system,
you may create it yourself. 

The file format may either be a JSON object or a scripted APL namespace. For example this:

~~~
:Namespace
      ProjectName←'FlipDB'
      ProjectSpace←'#.CarlisleRumba'
      Open←'Rumba' 'Utilities'  
      Load←'c:/Projects/APLTeam/Help'
      StartUp←'Initialize'
:EndNamespace
~~~

is equivalent to this:

~~~
{
      "ProjectName": "Rumba"
      "ProjectSpace": "#.CarlisleRumba"
      "Open": ["Rumba", "Utilities"] 
      "Load": "c:/Projects/APLTeam/Help"
      "StartUp": "Initialize"
}
~~~

## Configuration Parameters

**ProjectSpace** is the fully qualified path of the namespace for the project. This defaults to a root level namespace named after the last node name of the project folder. This parameter is overridden if a second argument is supplied by the OpenProject or LoadProject command.
 
**Open**  (:construction: Not yet implemented) is a list of zero or more additional projects to open. Each item of the list may be a simple
string containing the project folder, or a list itself of two strings, being the project folder
and the target namespace. The project folder may be a fully qualified or relative to the main project folder.   

**Load** (:construction: Not yet implemented) is a list of zero or more additional projects to load. The format is the same as for the Open parameter. 

**StartUp** (:construction: Not yet implemented) is an expression to be executed in the project namespace, after all included projects are opened or loaded.

**CaseCode** (:construction: Not yet implemented) is a boolean flag indicating whether or not Acre Desktop should use case-codes when creating file names.
The default value is 1. 
See [Item Names and File Names](https://github.com/the-carlisle-group/Acre-Desktop/wiki/Item-Names-and-File-Names) for details.