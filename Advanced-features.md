Navigate this page:


* [Overview](#overview)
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

`sourcefile` refers to files in the folder `APLSource/`, which keeps all APL source code files, hence the name.

`changefile` and `deletefile` refer to the folder `.acre/changes` which only exists in case either the acre config file carries a statement `KeepHistory←'On'` or such a statement is missing (because the default is "On"). See [Local Change History](local-change-history) for details.


### Source Filenames

Source files live in the folder `APLSource`.

The right argument must be the fully or relatively qualified name of a function, operator, variable, class, interface or scripted namespace in a namespace that is part of an open acre project.

The result is the fully qualified name of the source file. There might or might not be a source file with that name.

The extension of the file depends on the type of object. See [`Name Class`](#name-class) for details.

Examples with `CaseCode←'On'`:

```
      ⍝ #.myAcreProject is an open acre project
      #.myAcreProject.myDfns←{⍵}
      ⍝ First example:
      ≡⎕←'sourcefile'⎕se.acre.run '#.myAcreProject.myDfns'
 C:/.../myAcreProject/APLSource/myDfns-4.function 
2
      ⍝ Second example:
      ≡⎕←'sourcefile'⎕se.acre.run '#.myAcreProject.DoesNotExist'
 C:/.../myAcreProject/DoesNotExist-91.* 
2
      ⍝ Third example:
      ⍴'sourcefile'⎕se.acre.run 10⍴⊂'#.myAcreProject.myDfns'
10
      ⍝ Fourth example:
      ⍴'sourcefile'⎕se.acre.run '#.DoesNotEixst'
0
```

Notes:

* In the second example the file extension is `.*` because the object does not exist in the workspace and therefore the [name class](#name-class) cannot be determined.
* The result is always nested. In case the right argument is simple the length of the nested result is 1. If the right argument is a vector of text vectors (as in the third example) then the length of the result matches the length of the argument.
* If the object does not live inside an open acre project then the result is an empty vector, no matter whether the object actually exists or not.


### Change Filenames

The right argument must be the fully or relatively qualified name of a function, operator, variable, class, interface or scripted namespace in a namespace that is part of an open acre project.

The extension of the file is `.change`. Before that there is the [name Class](#name-class), also separated by a dot from the rest of the filename. The name class depends on the type of the object.

The result is the fully qualified name of the change file. There might or might not be a change file with that name.

Examples with `CaseCode←'On'`:

```
      ⍝ #.myAcreProject is an open acre project
      #.myAcreProject.myDfns←{⍵}
      ⍝ First example:
      ≡⎕←'changefile'⎕se.acre.run '#.myAcreProject.myDfns'
 C:/.../myAcreProject/APLSource/myDfns-4.function 
2
      ⍝ Second example:
      ≡⎕←'sourcefile'⎕se.acre.run '#.myAcreProject.DoesNotExist'
 C:/.../myAcreProject/DoesNotExist-91.* 
2
      ⍝ Third example:
      ⍴'changefile'⎕se.acre.run 10⍴⊂'#.myAcreProject.myDfns'
10
      ⍝ Fourth example:
      ⍴'changefile'⎕se.acre.run '#.DoesNotEixst'
0
```

* In the second example the file extension is `.*` because the object does not exist in the workspace and therefore the [name class](#name class) cannot be determined.
* The result is always nested. In case the right argument is simple the length of the nested result is 1. If the right argument is a vector of text vectors (as in the third example) then the length of the result matches the length of the argument.
* If the object does not live inside an open acre project then the result is an empty vector, no matter whether the object actually exists or not.

### Delete Filenames

The right argument must be the fully or relatively qualified name of a function, operator, variable, class, interface or scripted namespace in a namespace that is part of an open acre project.

The extension of the file is `.delete`. Before that there is the [name class](#name-class), also separated by a dot from the rest of the filename. The name class depends on the type of the object.

The result is the fully qualified name of the change file. There might or might not be a delete file with that name.

Examples with `CaseCode←'On'`:

```
      ⍝ #.myAcreProject is an open acre project
      #.myAcreProject.myDfns←{⍵}
      ⍝ First example:
      ≡⎕←'deletefile'⎕se.acre.run '#.myAcreProject.myDfns'
 C:/.../myAcreProject/.acre/changes/myDfns-4.*.delete 
2
      ⍝ Second example:
      ≡⎕←'deletefile'⎕se.acre.run '#.myAcreProject.DoesNotExist'
 C:/.../myAcreProject/.acre/changes/DoesNotExist-91.*.delete 
2
      ⍝ Third example:
      ⍴'deletefile'⎕se.acre.run 10⍴⊂'#.myAcreProject.myDfns'
10
      ⍝ Fourth example:
      ⍴'deletefile'⎕se.acre.run '#.DoesNotEixst'
0
```

* In the second example the file extension is `.*` because the object does not exist in the workspace and therefore the [name class](#name class) cannot be determined.
* The result is always nested. In case the right argument is simple the length of the nested result is 1. If the right argument is a vector of text vectors (as in the third example) then the length of the result matches the length of the argument.
* If the object does not live inside an open acre project then the result is an empty vector, no matter whether the object actually exists or not.


## Name class

The name class is added by acre to any change and/or delete files; it indicates the type of object. 

Examples:

```
      ⍝ First example
      #.vars←1 2 3
      ≡⎕←'nameclass'⎕SE.acre.run '#.vars'
 .array
2
      ⍝ Second example 
      #.dfns←{⍵}
      ≡⎕←'nameclass'⎕SE.acre.run '#.dfns'
 .function 
2
      ⍝ Third example
      ≡⎕←'nameclass'⎕SE.acre.run '#.DoesNotExist'
 .*
2
      ⍝ Fourth example
      ⍴'nameclass'⎕SE.acre.run '#.vars' '#.dfns'
2
```

* In the third example the file extension is `.*` because the object does not exist in the workspace and therefore the [name class](#name class) cannot be determined.
* The result is always nested. In case the right argument is simple the length of the nested result is 1. If the right argument is a vector of text vectors (as in the third example) then the length of the result matches the length of the argument.
* `nameclass` always returns a non-empty result, no matter whether the object(s) specified live inside an opened acre project or not.


## Item Name

`itemname` requires a [`Source File`](#source-filenames) as input. It is useful in case `CaseCode←'On'`. It returns the original item name without the coding involved to get around Window's inability to distinguish between lowercase and uppercase in folder names and file names. For details on the subject see [Item Names and File Names](item-names-and-file-names).

Examples with `CaseCode←'On'`:

```
      ⍝ #.myAcreProject is an open acre project
      #.myAcreProject.myDfns←{⍵}
      ⍝ First example:
      sf←'sourcefile'⎕se.acre.run '#.myAcreProject.myDfns'
      ≡⎕←'itemname'⎕se.acre.run sf
 '#.myAcreProject.myDfns'
2
      ⍝ Second example:
      ≡⎕←'itemname'⎕SE.acre.run 'sourcefile'⎕SE.acre.run'#.myAcreProject.DoesNotExist'
 #.myAcreProject.DoesNotExist 
2
      ⍝ Third example:
      ⍴'sourcefile'⎕se.acre.run 10⍴⊂'#.myAcreProject.myDfns'
10
      ⍝ Fourth example:
      ⍬≡⍴'itemname'⎕SE.acre.run 'sourcefile'⎕SE.acre.run'#.DoesNotExist'
1
```
Note that this does not work on either a change file or a delete file.

## Version number

To get acre's current version number:

```
      'version'⎕SE.acre.run ''
 Acre  4.2.0  2018-04-04 
```