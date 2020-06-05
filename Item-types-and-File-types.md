Acre Desktop stores every APL item in the project in its own text file. 
Acre Desktop classifies items as:

* array
* function
* operator
* class
* interface
* script

and originally used these as file name extensions for identification. Thus the type of an item was known from simply examining the file name extension. Although these are still valid for naming files on creation Acre Desktop will now rename them to the default filetypes recommended by Dyalog:

original | filetype
-------- | --------
.array | .apla
.function | .aplf
.operator | .aplo
.script | .apln
.class | .aplc
.interface | .apli

Each one of these item types, with the exception of array, is stored in a text file exactly as one would type it into the APL session editor, and is thus fixed in the workspace with `⎕FX` or `⎕FIX`. There is no metadata stored in the text file. It is easy to create new items in your project in the operating system by just creating a text file and typing in its definition.

Arrays are a special case. Acre Desktop introduces 
APLAN ([APL Array Notation](https://github.com/the-carlisle-group/Acre-Desktop/wiki/APL-Array-Notation)) to define arrays in code, similar to JSON. Such items are stored with the extension `.apla`. The APL programmer is free to remain blissfully unaware of APLAN, and let ACRE Desktop read and write arrays.

In addition, Acre Desktop defines three additional extensions for commonly occurring array types -

* charlist - for a vector of simple character vectors
* charmat - for a simple character matrix
* charstring - for a simple character string

No notation or special syntax is used for these. These are just text files where where each line represents either an item in a vector, a row in a matrix or a substring separated by lineends (U+000D). If on creating a project with variables or on adding a new variable to an existing project a variable conforms to one of these types, acre will designate it as such and give it the requisite extension. Otherwise it will be formatted with APLAN by default.

\- and one for very large arrays that would take an excessively long time to evaluate from APLAN:

* binary - for very large read-only arrays 

This can only be created from an existing array at the same time as a new project is created that contains it; and in that case all existing arrays are stored in that way. It requires the `-variables` option with the value `Binary`.

## Resolving Inconsistent Extension and Content
Acre Desktop will attempt to fix the item in the file according to the extension. 
If Acre Desktop cannot fix the item, a warning is printed in the session.

However, it is possible that the item can be fixed even if the extension does not correspond to the content.
This is true for operators masquerading as functions (and vice versa), and classes masquerading as interfaces (and vice versa). In these cases the item is fixed anyway but Acre Desktop issues a message and attempts to rename the file accordingly.

## Full list of recognised file extensions

File extension | ⎕NC | APL type 
-------------- | --- | --------
.apla | 2.1 | numeric, mixed and nested arrays, scalars and character arrays of more than 2 dimensions
.binary | 2.1 | large read-only arrays
.charstring | 2.1 | simple character string optionally with CR (U+000D) separators
.charmat | 2.1 | simple 2-D character matrix
.charlist | 2.1 | depth-2 list of character strings
.aplf | 3.1 3.2 | defined function
.aplo | 4.1 4.2 | defined operator
.apln | 9.1 | scripted namespace
.aplc | 9.4 | class
.apli | 9.5 | interface

The above list deliberately excludes certain item types that acre does not store, most of which, if they exist at all, are likely to be created or exposed each time the project or application is run.
* Primitive functions and operators assigned to names - `log←⍟`, `power←*`
* External variables and functions - exposed by `⎕MAP`, `⎕XT`, `⎕NA`, `⎕USING` &c.
* Derived functions, operators and trains - `sum←+⌿`, `twice←⍣2`, `ave←+⌿÷≢`
* References to namespaces and functions - `UT←##.Utilities`, `fd←UT.FormatDate`
* Namespaces being assigned results of monadic `⎕NS`
* Instances of classes and GUI items created by `⎕NEW` or `⎕WC`

Two other, permanently resident types are not stored _individually_ by acre:
* Container- or non-scripted spaces - results of dyadic `⎕NS`; stored vicariously by their members' being stored individually; they leave no footprint if empty.
* Members of scripted spaces & classes are stored within the script and require no further attention by acre.
