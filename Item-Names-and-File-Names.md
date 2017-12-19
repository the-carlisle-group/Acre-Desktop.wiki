_This page is a proposal. Nothing is implemented. It is here to support discussion over on the issues tab._

# Item Names and File Names
 
Every item in a project has a file name associated with it. 
APL is case sensitive. Some operating systems, like Windows and Mac OS, are not. This presents a problem. 
Acre Desktop solves this by inserting a **case code** between the file name and the extension. 
Consider the four functions getdata, getData, GetData, and GetDATA. These are named as: 

~~~
getdata.0.function
getData.8.function
GetData.72.function
GetDATA.79.function
~~~

The case code serves two separate but related purposes; it guarantees a unique file name, and it encodes the casing of the item name.  If the file casing should ever be lost due to the operating system or some ill-behaved third party software, Acre will know about it and can restore the casing.

There is no need for the programmer to ever compute a case code. When creating a file manually in the operating system, the case code may simply be omitted if there is no file name conflict. Acre will add the appropriate case code when it opens the project.  If there is a conflict, any random case code or any set of alpha-numeric characters may be used. Acre will rewrite the correct case code when it opens the project.

## Resolving Inconsistent Names and Case Codes
The external file name, the case code, and the internal item name are normally consistent. But because files may be directly edited or created in the operating system, and because third party software may not respect case preservation, it is possible that conflicts may arise.  Acre Desktop handles these as follows:

1. **The internal and external names exactly match, but the case code is missing or incorrect.** This is assumed to be a manually created item. Acre Desktop rewrites the case code.
A light, informational message is issued on opening the project, displaying the specific items renamed.

2. **The internal and external names loosely match, and the case code corresponds to the internal name.** It is assumed that the external name’s case was lost by the operating system or by third party software. Acre Desktop rewrites the external name.  A light warning message is issued on opening the project, displaying the specific items renamed.

3. **Any other mismatch.**
It is assumed that something is fundamentally wrong with the item. A strongly worded warning message is displayed in the session, displaying the specific items.  The programmer is urged to take immediate action to resolve the conflict manually by editing or renaming the offending files.

Regardless of any inconsistency, Acre Desktop fixes the item in the workspace according to the internal name if possible. 

## Computing the Case Code
The case code is computed with:
~~~
            f←{2⊥⍵≠819⌶⍵}
            f¨'getdata' 'getData'  'GetData'  'GetDATA'
      0 8 72 79
~~~
## Caseless Projects
If a project has no case name conflicts, and none are expected to arise, the project may be created as a **caseless** project.  In a caseless project, Acre Desktop dispenses with the case code, and does not allow “duplicate” names.  Furthermore, no effort is made to preserve case for namespaces (folder names), or for items that do not have internal names like arrays. The case code schema is designed to gracefully disappear for projects where it is not needed, or for use on operating systems that are case sensitive.

With caseless projects, a slightly different, simpler set of rules applies for inconsistent names:

1. **The internal and external names loosely match.** It is assumed that the external name's case has been lost by the operating system or third party software. Acre Desktop rewrites the external name. A light warning message is issued on opening the project, displaying the specific renamed item.

2. **The internal and external names do not loosely match.** It is assumed that something is fundamentally wrong with the item. A strongly worded warning message is displayed in the session, displaying the specific items.  The programmer is urged to take immediate action to resolve the conflict manually by editing or renaming the offending files.

  
