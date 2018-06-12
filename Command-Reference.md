Navigate this page:
* [CreateProject](#createproject)
* [OpenProject](#openproject)
* [LoadProject](#loadproject)
* [Projects](#projects)
* [Stats](#stats)
* [Changes](#changes)
* [PurgeHistory](#purgehistory)
* [Undo](#undo)
* [Redo](#redo)
* [Erase](#erase)
* [Restore](#restore)
* [Refresh](#refresh)

## CreateProject

`]Acre.CreateProject projectfolder projectspace [casecode]`

Creates a new project *projectfolder* with source code in *projectspace*.
If the optional parameter casecode is 1 (the default value), item file names are written with case codes.
 
The project folder must not exist. If you want to override an existing project folder, you must first delete it in the operating system. 

The minimum requirement for a folder to be considered a project folder is the existence of a sub folder named *APLSource* or a text file named acreconfig.txt. It is thus very easy to create a project by hand in the operating system.

If the project space does not contain an item called `quadVars` a scripted namespace will be created with that name that will reset the system variables `⎕IO` `⎕ML` and `⎕WX` in the project space to their current values when the project is next opened. It may be amended, cloned or deleted. Cloning it into sub-spaces will easily allow the controlling of the environment further down the space-tree.

## OpenProject
 
`]Acre.OpenProject projectfolder [projectspace] `

Opens *projectfolder* into the *projectspace*, if provided, else into the projectspace specified in acreconfig.txt file, if provided, else into a root level namespace named after the last node name of the project folder.

*OpenProject* recognises the [-track](https://github.com/the-carlisle-group/Acre-Desktop/wiki/Session-Options#tracking-changes) and [-dependencies](https://github.com/the-carlisle-group/Acre-Desktop/wiki/Session-Options#controlling-dependencies) modifiers.

If the target projectspace already exists, it is completely overwritten. 
If the target projectspace is the root, #, the workspace is effectively cleared before instantiating the project code.
Each path segment of the projectspace will be created if necessary.

A project may not be tracked underneath another tracked project. 

A tracked project is closed by expunging its projectspace, or by opening another project into the same target space.

## LoadProject

`]Acre.LoadProject projectfolder [projectspace]`

Loads *projectfolder* into the *projectspace*, if provided, else into the projectspace specified in acreconfig.txt file, if provided, else into a root level namespace named after last node name of the project folder.

*Opening* a project is distinguished from *loading* a project. Opening a project instantiates the code in the workspace for development. Acre Desktop monitors all changes made in the APL session to the code in the project. Loading a project instantiates the code in the workspace, but Acre does not monitor it.

If the target projectspace already exists, it is completely overwritten. 
If the target projectspace is the root, #, the workspace is effectively cleared before instantiating the project code.
Each path segment of the projectspace will be created if necessary.

LoadProject is identical to OpenProject, with the exception that a project may be loaded anywhere, and is NOT subject to the restriction that it may not be opened underneath another project. In addition, a loaded project is not monitored by
Acre Desktop. 

## Projects

`]Acre.Projects`

List open projects. Acre displays the project folder, the project namespace, and possibly other useful information for each project.

## Stats

`]Stats projectspace`

Display detailed project statistics, including number of functions, variables, etc.

## Changes

`]Changes (projectspace|item)`

Display recent changes to project or to specific item. If a project space is provided, a list of recent changed items names is displayed. If a specific item is provided, a list of the recent source code is displayed.

## PurgeHistory

`]PurgeHistory (projectfolder|projectspace)`

Purge change history for a project.

`]acre.PurgeHistory ` has no affect with `KeepHistory←'Off'`

## Undo

`]Acre.Undo item`

Undo most recent change to an item. Subject to local change history.

Note that `]acre.Undo` is only available with `KeepHistory←'On'`

## Redo

`]Acre.Redo item`

Redo the most recent undo.

Note that `]acre.Redo` is only available with `KeepHistory←'On'`

## Erase

`]Acre.Erase (namespace|item[s])`

Erase one or more items named explicitly or as members of a namespace and its sub-tree.  

If the argument resolves to more than 50 items confirmation is sought as:
```
      ]acre.erase project.space
This will erase 243 items
please restart within 1 minute with code: -confirm="code"
```
where "code" is a case-agnostic alphanumeric string.
Repeat the command as:
```
      ]acre.erase project.space -c="code"
```
The need for confirmation can be precluded by supplying the code `-c="off"` when first issuing the command however many items there are.

## Restore

`]Acre.Restore item`

Restore deleted item subject from the local change history.

## Refresh

`]Acre.Refresh projectspace` 

Bring in any changes made to the projectspace. Changes are identified by investigating the APLSource\ folder.
