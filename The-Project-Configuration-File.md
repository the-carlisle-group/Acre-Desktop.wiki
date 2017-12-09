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

**ProjectName** defines the name of the project. 

**ProjectSpace**

**Open**

**Load**

**StartUp**




## ProjectName
