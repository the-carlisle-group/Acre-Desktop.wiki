> **_Note: this is work in progress!_**

Navigate this page:


* [Overview](#overview])
* [File Names](#file-names)
  * [Source Files](#source-filenames)
  * [Change Files](#change-filenames)
  * [Delete Files](#delete-filenames)
* [Name Class](#name-class)
* [Item Name](#item-name)
* [Version Number](#version-number)

## Overview
Acre desktop is designed to offer as few commands as possible. Those commands should suffice for the vast majority of your work.

However, there are advanced features available you might well need every now and then. All these features are available via the `⎕se.acre.run` function which becomes available once _any_ acre user command is executed, forcing acre to be loaded into `⎕SE`.

BTW, the easiest way to achive that is to ask acre for a list of open projects with

```
      ]acre.Projects
```

## File names

There are three methods available associated with filenames: `sourcefile`, `changefile` and `deletefile`. All return a fully qualified filename.

`sourcefile` refers to files in the folder `APLSource/`, which keeps all APL files, hence the name.

`changefile` and `deletefile` refer to the folder `.acre/changes` which only exists in case either the acre config file carries a statement `KeepHistory←'On'` or such a statement is missing because the default is "On". See [Local Change History](#local-change-history) for details.


### Source Filenames

Source files live in the folder `APLSource`.

The right argument must be the fully or relatively qualified name of a function, operator, variable, class, interface or scripted namespace in a namespace that is part of an open acre project.

The result is the fully qualified name of the source file. There might or might not be a source file with that name.

The extension of the file depends on the type of object. See [`nameclass`](#name-class) for details.

Example with `CaseCode←'On'`:

```
      ⍝ #.myAcreProject is an open acre project
      #.myAcreProject.myDfns←{⍵}
      'sourcefile'⎕se.acre.run'#.myAcreProject.myDfns'
C:/.../myAcreProject/APLSource/myDfns-4.function 
      'sourcefile'⎕se.acre.run'#._Fire.DoesNotExist'
C:/.../myAcreProject/DoesNotExist-91.* 
```

In the second example the file extension is `.*` because the object does not exist in the workspace and therefore the [name class](#name class) cannot be determined.


### Change Filenames

The right argument must be the fully or relatively qualified name of a function, operator, variable, class, interface or scripted namespace in a namespace that is part of an open acre project.


The extension of the file is `.change`. Before that there is the [name class](#name-class), also separated by a dot from the rest of the filename. The name class depends on the type of the object.

The result is the fully qualified name of the change file. There might or might not be a change file with that name.

Example with `CaseCode←'On'`:

```
      ⍝ #.myAcreProject is an open acre project
      #.myAcreProject.myDfns←{⍵}
      'changefile'⎕se.acre.run'#.myAcreProject.myDfns'
C:/.../myAcreProject/APLSource/myDfns-4.function 
```

Note that in case the object does not exist the name class is `.*`.

The result is the fully qualified name of the change file.

### Delete Filenames

The right argument must be the fully or relatively qualified name of a function, operator, variable, class, interface or scripted namespace in a namespace that is part of an open acre project.

The extension of the file is `.delete`. Before that there is the [name class](#name-class), also separated by a dot from the rest of the filename. The name class depends on the type of the object.

The result is the fully qualified name of the change file. There might or might not be a delete file with that name.

Example with `CaseCode←'On'`:

```
      ⍝ #.myAcreProject is an open acre project
      #.myAcreProject.myDfns←{⍵}
      'deletefile'⎕se.acre.run'#.myAcreProject.myDfns'
C:/.../myAcreProject/.acre/changes/myDfns-4.*.delete 
```

Note that in case the object does not exist in the workspace the name class is `.*`.

The result is the fully qualified name of the change file. There might or might not be a delete file with that name.


### Name class

The name class is added by acre to any change and/or delete files; it indicates the type of object. 

Examples:

```
      #.vars←1 2 3
      'nameclass'⎕SE.acre.run'#.vars'
.array 
      #.dfns←{⍵}
      'nameclass'⎕SE.acre.run'#.dfns'
 .function 
```

In case the object does not exist in the current workspace the name class cannot be determined. In this case `.*` is returned:

```
      'nameclass'⎕SE.acre.run'#.DoesNotExist'
.* 
```

The object specified does not have to live in a namespace that is part of an open acre project.


## Version number

To get acre's current version number:

```
      'version'⎕SE.acre.run ''
 Acre  4.2.0  2018-04-04 
```