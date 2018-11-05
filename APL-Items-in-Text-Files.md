Acre Desktop stores every APL item in the project in its own text file. 
Acre Desktop classifies items as:

* array
* function
* operator
* class
* interface
* script

and originally used these as file name extensions for identification. Thus the type of an item was known from simply examining the file name extension. Although these are still valid for naming files on creation Acre Desktop will now rename some of them to the default filetypes recommended by Dyalog:

original | filetype
-------- | --------
.function | .aplf
.operator | .aplo
.script | .apln
.class | .aplc
.interface | .apli

Each one of these item types, with the exception of array, is stored in a text file exactly as one would type it into the APL session editor, and is thus fixed in the workspace with `⎕FX` or `⎕FIX`. There is no metadata stored in the text file. It is easy to create new items in your project in the operating system by just creating a text file and typing in its definition.

Arrays are a special case. Acre Desktop introduces 
APLAN ([APL Array Notation](https://github.com/the-carlisle-group/Acre-Desktop/wiki/APL-Array-Notation)) to define arrays in code, similar to JSON. The APL programmer is free to remain blissfully unaware of APLAN, and let ACRE Desktop read and write arrays.

In addition, Acre Desktop defines three additional extensions for commonly occurring array types:

* charlist - for a vector of simple character vectors
* charmat - for a simple character matrix
* charstring - for a simple character string

No notation or special syntax is used for these. These are just text files where where each line
represents either an item in a vector, a row in a matrix or a substring separated by lineends (U+000D).

## Resolving Inconsistent Extension and Content
Acre Desktop will attempt to fix the item in the file according to the extension. 
If Acre Desktop cannot fix the item, a warning is printed in the session.

However, it is possible that the item can be fixed even if the extension does not correspond to the content.
This is true for operators masquerading as functions (and vice versa), and classes masquerading as interfaces (and vice versa). In these cases, the item is fixed anyway, but Acre Desktop prints a warning in the session, encouraging the programmer to rename the file.

    