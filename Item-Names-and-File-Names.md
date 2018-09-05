Every item in a project has a file name associated with it. 
APL is case sensitive. Some operating systems, like Windows and Mac OS, are not. This presents a problem. 

Acre Desktop solves this by inserting a **case code** between the file name and the extension. 
Consider the six functions `getdata`, `GetData`, `getData`, `GetData`, `GetDATA`, and `GETDATA`. The correspondings files are named as: 

~~~
getdata-0.function
Getdata-1.function
getData-8.function
GetData-9.function
GetDATA-79.function
GETDATA-7f.function
~~~

The case code serves two separate but related purposes; it guarantees a unique file name, and it encodes the casing of the item name.  If the file casing should ever be lost due to the operating system or some ill-behaved third party software, Acre Desktop will know about it and can restore the casing.

There is no need for the programmer to ever compute a case code. When creating a file manually in the operating system, the case code may simply be omitted if there is no file name conflict. Acre will add the appropriate case code when it opens the project.  If there is a conflict, any random case code or any set of alpha-numeric characters may be used. Acre will rewrite the correct case code when it opens the project.

## Resolving Inconsistent Names and Case Codes
The external file name, the case code, and the internal item name are normally consistent. But because files may be directly edited or created in the operating system, and because third party software may not respect case preservation, it is possible that conflicts may arise.  Acre Desktop handles these as follows:

* Acre Desktop first resolves the external name by applying the case codes, if any and irrespective of the setting of the `CaseCode` parameter, to the respective folder and file names. Where there is no case code the casing of the filename is assumed to be correct. This is then the target name for the item represented in the file.

* Regardless of any inconsistency, the item is fixed in the workspace according to the internal name if possible and the target name for arrays which have no internal name. If the item will not fix a message is displayed to that effect.

* The actual name fixed is then used to generate a _correct_ name for the complete file path. Any discrepancy will then cause a message to be displayed informing the user that "_target name_ **fixed as** _actual name_" and an attempt will be made to rename the file and possibly containing folders to reflect the reality. If the file cannot be renamed a message is displayed to that effect.

## Computing the Case Code
The case code is computed by taking the base 16 representation of the base 2 number indicated by flagging uppercase letters in reverse order:
~~~
      f←{
            b←{(~∧\⍵=0)/⍵}⌽⍵≠819⌶⍵
            n←1⌈⌈(≢b)÷4
            r←(n,4)⍴(-n×4)↑b
            '0123456789abcdef'[2⊥⍉r]
         }  


      f¨'getdata' 'Getdata' 'getData' 'GetData' 'GetDATA' 'GETDATA' 
0  1  8  9  79  7f
~~~
This technique has several useful properties. An all-lowercase name has a case code of "0". A name with one and only one uppercase letter in the first position has a case code of "1". CameCased names tend to be relatively low numbers. Finally, there is no limit on the length of the name. 

## The CaseCode Configuration Parameter
The use of case codes in file names is controlled by the CaseCode configuration parameter in the project's configuration file. 

If CaseCode is 'On' (the default) case codes are inserted and enforced in file names. If CaseCode is 'Off', case codes are not used and are removed if present. The CaseCode parameter may be explicitly set when creating a project by use of the `-casecode=` modifier:

~~~
      ]CreateProject ProjectFolder ProjectSpace -CaseCode=on|off
~~~

If a potential project has no case name conflicts, and none are expected to arise, it may be appropriate to set the CaseCode to 'Off'.  When the CaseCode is 'Off', Acre Desktop dispenses with the case code in file and folder names. 

It is left up to the operating system to determine if otherwise identical but differently cased names are allowed. Furthermore, no effort is made to preserve case for namespaces (folder names), or for items that do not have internal names like arrays. The case code schema is designed to gracefully disappear for projects where it is not needed, or for use on operating systems that are case sensitive.
=======

When the CaseCode is set to 'off', a slightly different, simpler set of rules applies for inconsistent names:

1. **The internal and external names loosely match.** It is assumed that the external name's case has been lost by the operating system or third party software. Acre Desktop rewrites the external name. A light warning message is issued on opening the project, displaying the specific renamed item.

2. **The internal and external names do not loosely match.** It is assumed that something is fundamentally wrong with the item. A strongly worded warning message is displayed in the session, displaying the specific items.  The programmer is urged to take immediate action to resolve the conflict manually by editing or renaming the offending files.

<<<<<<< HEAD
In general, the CaseCode parameter is set once when the project is created and not changed. However, nothing prevents it from being changed, and Acre Desktop does nothing special; it simply applies the rules above.

Thus, if an existing project's CaseCode property is changed from 0 to 1, then upon opening, Acre will rename every file and folder in the project, inserting the case code. Conversely if the CaseCode parameter is changed from 1 to 0, then upon opening, Acre Desktop will warn that every single file has a name that does not match the internal item name, and that action should be taken to correct this.

The appropriate way to change the CaseCode property of a project is to open or load the project and then create a new project.
   
=======
In general, the CaseCode parameter is set once when the project is created and not changed. However, nothing prevents it from being changed, and AcreDesktop does nothing special; it simply applies the rules above.

Thus, if an existing project's CaseCode property is changed from 'off' to 'on', then upon opening, Acre will rename every file and folder in the project, inserting the case code. Conversely if the CaseCode parameter is changed from 'on' to 'off', then upon opening, Acre Desktop will reverse the process for every file and folder that does not cause a conflict while warnings are issued for any which cannot thus be renamed.

The appropriate way to change the CaseCode property of a project is to open or load the project and then create a new project.
>>>>>>> 6c2367ee30edb45d303ed90f0de7c51fc0cb9e81
