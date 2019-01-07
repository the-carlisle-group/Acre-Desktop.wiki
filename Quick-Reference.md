## Commands

|Command        |Description                  |Syntax                                
|---------------|-----------------------------|--------------------------------------
|Changes        |List recent changes          |`]Changes` (space\|Item) [-w]
|Close          |stop tracking a project       |`]Close` space
|CreateProject  |Create a new project         |`]CreateProject` folder space [-c] [-k]
|EditArray      |Edit any array               |`]EditArray` variableName
|Erase          |Erase items from a project   |`]Erase` (namespace\|item[s])
|FromAPLAN      |Evaluate APLAN expression    |`]FromAPLAN` name\|"expression"
|Log            |Control log display          |`]Log hide`\|`show`\|`clear`\|no. rows to get
|OpenProject    |Open project                 |`]OpenProject` folder [space] [-t] [-d]
|Projects       |List projects                |`]Projects` [-w]
|PurgeHistory   |Purge change history         |`]PurgeHistory` (folder\|space)
|Redo           |Redo last change `]Undo`(ne) |`]Redo` item
|Refresh        |Updates the WS from files    |`]Refresh` namespace
|Restore        |Bring back items `]Erase`(d) |`]Restore` item[s]
|SetChanged     |Saves an object to file      |`]SetChanged` name
|Stats          |Display project statistics   |`]Stats` space
|ToAPLAN        |Format a value as APLAN      |`]ToAPLAN` name\|"expression"
|Undo           |Undo last saved change       |`]Undo` item

**Legend** - see [Session Options](https://github.com/the-carlisle-group/Acre-Desktop/wiki/Session-Options)

|Letter|Full
|-|-
|c|casecode
|t|track
|d|dependencies
|k|keephistory
|w|when

## Configuration Parameters

|Parameter      |Description                                      |Default
|---------------|-------------------------------------------------|---------------------------
|CaseCode       |Use case codes "On" or "Off".                    |"On"
|KeepHistory    |Should acre keep a local history of all changes? |"On"
|Open           |A list of additional projects to open.           |n/a
|ProjectSpace   |The namespace for the project.                   |Defined by `]CreateProject`
|Startup        |An expression to execute on open or load.        |None