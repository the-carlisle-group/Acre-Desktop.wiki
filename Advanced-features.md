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
Acre desktop is designed to offer as few commands as possible. Those commands should suffice for 90% of your work.

However, there are advanced features available you might well need every now and then. All these features are available via the `⎕se.acre.run` function which becomes available once _any_ acre user command is executed, forcing acre to be loaded into `⎕SE`.

## File names

There are three methods available associated with filenames. All return a fully qualified filename.

## Change Filenames

Change as well as delete files live in the folder `.acre/changes` which only exists in case either the acre config file carries a statement `KeepHistory←'On'` or such a statement is missing because the default is "On".

The extension of the file depends on the type of object. See [`nameclass`](#name-class) for details.

You can request the name of a change file by specifying an object in the workspace:

```
      'changefile'⎕SE.acre.run #.Foo.Whatever
```

The right argument must be the fully qualified name of any object (function, operator, variable, class, interface, scripted namespace) in the current workspace. 

The result is the fully qualified name of the change file.

## Delete Filenames

Change as well as delete files live in the folder `.acre/changes` which only exists in case either the acre config file carries a statement `KeepHistory←'On'` or such a statement is missing because the default is "On".

The extension of the file depends on the type of object. See [`nameclass`](#name-class) for details.

You can request the name of a delete file by specifying an object in the workspace:

```
      'deletefile'⎕SE.acre.run #.Foo.Whatever
```

The right argument must be the fully qualified name of any object (function, operator, variable, class, interface, scripted namespace) that was once part of the project before it was deleted by executing the command `]acre.Erase`.

The result is the fully qualified name of the delete file.

## Source Filenames

Source files live in the folder `APLSource`.

You can request the name of a source file by specifying an object in the workspace:

```
      'sourcefile'⎕SE.acre.run #.Foo.Whatever
```

The right argument must be the fully qualified name of any object (function, operator, variable, class, interface, scripted namespace) in the current namespace.

The result is the fully qualified name of the source file.


## Name class

This is the file extension used by acre in order to signal the type of object.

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

## Version number

To get acre's current version number:

```
      'version'⎕SE.acre.run ''
 Acre  4.2.0  2018-04-04 
```
