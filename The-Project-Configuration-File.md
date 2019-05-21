A project has a configuration file in it's root folder.
The file is named **acre.config** (though the old, now deprecated name **acreconfig.txt** is still supported for the time being), and it is a simple text file.
It is part of the project and should be stored in any source code management system.
The file is optional, as is every parameter in it.
Acre creates this file for you when you use the `]CreateProject` command.
If you are creating a project from scratch in the operating system,
you may create it yourself.

The file format may be an APLAN object or a JSON namespace. For example this:

~~~
[
      ProjectName←'FlipDB'
      ProjectSpace←'#.CarlisleRumba'
      Open←'Rumba' 'Utilities'
      StartUp←'Initialize'
      KeepHistory←'On'
      CaseCode←'On'
      SCMexit←''
      Variables←'Off'
      MyCustomField←'possibly required by ancillary software'
]
~~~

is equivalent to this:

~~~
{
      "ProjectName": "FlipDB",
      "ProjectSpace": "#.CarlisleRumba",
      "Open": ["Rumba", "Utilities"],
      "StartUp": "Initialize",
      "KeepHistory": "On",
      "CaseCode": "On"
      "SCMexit": "",
      "Variables": "Off",
      "MyCustomField": "possibly required by ancillary software"
}
~~~

Notes:

* Any validly named values can be added to the file but a limited few are expected and reserved by acre.
* The default is the APLAN format.
* The JSON format is deprecated and will be removed in a future release.
* JSON was introduced only in Dyalog 15.0, so if you need to use acre with older versions than 15.0 then you must avoid JSON anyway.
* The same is true for versions 17.0 or later where the JSON related _I-beams_ have been replaced with system function `⎕JSON` that is not expected to be implemented in acre.

## Reserved Configuration Parameters
* [ProjectSpace](#ProjectSpace)
* [Open](#Open)
* [StartUp](#StartUp)
* [CaseCode](#CaseCode)
* [KeepHistory](#KeepHistory)
* [Variables](#Variables)
* [SCMexit](#SCMexit)
### ProjectSpace
**ProjectSpace** is the fully qualified path of the namespace for the project. This defaults to a root level namespace named after the last node name of the project folder. This parameter is overridden if a second argument is supplied by the `]OpenProject` command.
### Open
**Open**   is a list of zero or more additional projects to open. Each item of the list is a simple string equivalent to the command string that would follow a `]OpenProject ...` command. It will contain the project folder and optionally the target namespace and the `-track` and `-dependencies` modifiers.

The project folder may be fully qualified or relative to the main project folder. If the path of the project folder contains blanks it must be double-quoted within the enclosing quotes.
### Startup
**StartUp**  is an expression to be executed in the project namespace of a tracked project, after all included projects are opened. Function calls should be fully qualified or relative to the project space.
### CaseCode
**CaseCode** is a boolean flag (values "On" or "Off") indicating whether or not Acre Desktop should use case-codes when creating file names. 
The default value is "Off" since version 4.9; before that the default was "on".
If the `-casecode` modifier is specified in `]CreateProject` then its value is preserved as the value of this parameter.

See [Item Names and File Names](https://github.com/the-carlisle-group/Acre-Desktop/wiki/Item-Names-and-File-Names) for details.
### KeepHistory
**KeepHistory** is a boolean flag (values "On" or "Off") indicating whether or not Acre Desktop should store the history of workspace items.
The default value is "Off" since version 4.9; before that the default was "on". When switched "off", the commands `]Changes`, `]Restore`, `]Undo`, `]Redo` and `]PurgeHistory` are disabled.
If the `-keephistory` modifier is specified in `]CreateProject` then its value is preserved as the value of this parameter.

See [Local Change History](https://github.com/the-carlisle-group/Acre-Desktop/wiki/Local-Change-History) for further details.

### Variables
**Variables** is a boolean flag (values "On" or "Off") indicating whether or not Acre Desktop should store variables newly created in the editor by default. The default value is "Off".
If the `-variables` modifier is specified in `]CreateProject` then its value is preserved as the value of this parameter.

In either case the `]SetChanged` command will be honoured as will changes to a variable already having an associated source file.

### SCMexit
**SCMexit** is a string that is either empty or contains the fully qualified name (_FQN_) of a defined function.
If the function exists it will be called dyadically and will be expected to return a result. 
* Its right argument will be...
  * [1] the _FQN_ of the edited item
  * [2] its original value
  * [3] its newly edited value 
  * [4] the full path name of the sourcefile that is expected to contain it
* Its left argument will be a clone of the internal namespace represented by the config file associated with the tracked project to which the item belongs; this is provided in case the exit function requires reserved or non-reserved values from the config file. 
* Its result may be anything, but two specific results cause different behaviour:
  * Boolean scalar or 1-item vector `1` tells acre not to continue, assuming that the exit function has performed the necessary processing, but to exit the editor.
  * Boolean scalar or 1-item vector `0` tells acre not to continue, assuming that the exit function has performed the necessary processing, but to remain in the editor.
  * Any other result leaves acre to carry out its normal processing saving the item to its sourcefile and to a changefile if [keephistory](#KeepHistory) is "On".