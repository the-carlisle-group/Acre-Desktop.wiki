## Commands

~~~
 Command        Description                        Syntax
 =======        =============================      ==============================================
 CreateProject  Create a new project               ]CreateProject folder space [casecode]
 OpenProject    Open project for development       ]OpenProject folder [space]
 LoadProject    Load project for use               ]LoadProject folder [space]
 Projects       List projects                      ]Projects
 Stats          Display project statistics         ]Stats space
 Changes        List recent changes                ]Changes (space|Item)
 PurgeHistory   Purge change history               ]PurgeHistory (folder|space)
 Undo           Undo last saved change             ]Undo item
 Redo           Redo last change ]Undo(ne)         ]Redo item
 Erase          Erase items from a project         ]Erase (namespace|item[s])
 Restore        Bring back items ]Erase(d)         ]Restore item[s]
 FromAPLAN      Evaluate an APLAN expression       ]FromAPLAN name|"expression"
 ToAPLAN        Format a value as APLAN            ]ToAPLAN name|"expression"
~~~

## Configuration Parameters

~~~
Parameter       Description                                         Default
=========       =================================================== =====
CaseCode        Use case codes (1 or `'On'`) or not (0 or `'Off'`). `'On'`
KeepHistory     Should acre keep a local history of all changes?    `'On'`
Load            A list of additional projects to load.              n/a
Open            A list of additional projects to open.              n/a
ProjectSpace    The namespace for the project.                      Defined by `]CreateProject`
Startup         An expression to execute on open or load.           None
~~~

:construction: Parameter CaseCode under construction.
 