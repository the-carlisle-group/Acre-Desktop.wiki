## CreateProject

`]Acre.CreateProject projectfolder projectspace `

Creates a new project *projectfolder* with source code in *projectspace*.  
The project folder must not exist. If you want to override an existing project folder, you must first delete it in the operating system. The project name is automatically specified as the leaf-node name of the project folder. 
This may be changed by *editing the project configuration file {projectfolder}/acreconfig.txt.

It is also possible to create a project from scratch in the operating system by creating a new folder for the project,
and putting in either a sub folder named *APLSource* or a text file named acreconfig.txt. The existence of either one of these items in a folder indicates to Acre Desktop that the folder is an Acre project folder. Both the APLSource sub folder and the configuration file may be empty.    

## OpenProject
 
`]Acre.OpenProject projectfolder [projectspace] `

Opens *projectfolder* into the *projectspace*, if provided, else into the projectspace specified in acreconfig.txt file, if provided, else into #.{ProjectName}.

*Opening* a project is distinguished from *loading* a project. Opening a project instantiates the code in the workspace for development. Acre Desktop monitors all changes made in the APL session to the code in the project. Loading a project instantiates the code in the workspace, but Acre does not monitor it.

If the target projectspace already exists, it is completely overwritten. 
If the target projectspace is the root, #, the workspace is effectively cleared before instantiating the project code.
Each path segment of the projectspace will be created if necessary.
A project may not be opened underneath another project. 

A project is closed by expunging its projectspace, or by opening another project into the same target space.

## LoadProject

`]Acre.LoadProject projectfolder [projectspace]`

Loads *projectfolder* into the *projectspace*, if provided, else into the projectspace specified in acreconfig.txt file, if provided, else into #.{ProjectName}.

*Opening* a project is distinguished from *loading* a project. Opening a project instantiates the code in the workspace for development. Acre Desktop monitors all changes made in the APL session to the code in the project. Loading a project instantiates the code in the workspace, but Acre does not monitor it.

If the target projectspace already exists, it is completely overwritten. 
If the target projectspace is the root, #, the workspace is effectively cleared before instantiating the project code.
Each path segment of the projectspace will be created if necessary.

LoadProject is identical to OpenProject, with the exception that a project may be loaded anywhere, and is NOT subject to the restriction that it may not be opened underneath another project. In addition, a loaded project is not monitored by
Acre Desktop. 

## Erase

`]Acre.Erase items`

Erase one or more items.  

## Restore

`]Acre.Restore items`

Restore one or more deleted item, subject to local change history.

## Undo

`]Acre.Undo items`

Undo most recent change to one or more items. Subject to local change history.

## Redo

`]Acre.Redo itmes`

Redo the most recent undo. 


## Projects

`]Acre.Projects`

List open projects. Acre displays the project name, the project folder, and the project namespace. 

## Stats

`]Stats projectname`

Display project statistics.

