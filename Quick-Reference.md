## Commands

| Command | Description | Syntax | Options |                               
|---------|-------------|--------|---------|
| Changes | List changed items in project or changes to one | space \| item | -when |
| Close | Close (stop tracking) a tracked project | space |
| CreateProject | Create a new project | folder space | -casecode -keephistory -variables |
| EditArray | Edit any named array. In APLAN if not regular text. | item |
| Erase | Erase an item, items or a space from a tracked project | item(s) \| space | -confirm |
| FromAPLAN | Evaluate an APLAN expression | name \| "expression" |
| Log | Hide, show, clear or request all or n msgs from the log | **hide** \| **show** \| **file** \| **clear** \| **all** \| **find** "string" \| number |
| OpenProject | Load project code into ws for development | folder [space] | -dependencies -track |
| Projects | List spaces & folders of all tracked projects. | | -when |
| PurgeHistory | Fix changes to a tracked project | space \| item |
| Redo | Re-apply last undone change. | item(s) |
| Refresh | Update tracked project with source changes since previous | space |
| Restore | Bring back items ]erased | item |
| SetChanged | Write items as if changed in the editor | item(s) \| space |
| Stats | Project Statistics | space |
| ToAPLAN | Format a value as APLAN | name \| "expression" |
| Undo | Revert to previous version | item(s) |

For option values and defaults - see individual commands in [Command Reference](https://github.com/the-carlisle-group/Acre-Desktop/wiki/Command-Reference)

## Configuration Parameters

|Parameter      |Description                                      |Default
|---------------|-------------------------------------------------|---------------------------
|CaseCode       |Should acre add case codes to filenames?         |'Off' (vs 'On')
|KeepHistory    |Should acre keep a local history of all changes? |'Off' (vs 'On')
|Open           |A list of additional projects to open.           |''
|ProjectSpace   |The namespace for the project.                   |Defined by `]CreateProject`
|Startup        |An expression to execute on open.                |''
|Variables      |Should acre save edited variables?               |'Off' (vs 'On')