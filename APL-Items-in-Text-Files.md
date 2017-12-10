Acre Desktop stores every APL item in the project in its own text file with a .dyalog extension. 
APL item types are:

* Variables
* Functions
* Operators
* Classes
* Interfaces
* Namespace Scripts

Each one of these item types, with the exception of variables, is stored in a text file exactly as one would type it into the APL session editor, and is thus fixed in the workspace with ⎕FX or ⎕FIX. There is no metadata stored in the text file. It is easy to create new items in your project in the operating system by just creating a text file and typing in a function definition.

Variables are a special case. Acre Desktop introduces APLAN (APL Array Notation) to define arrays in code, similar to JSON. and :Array to fascilitate storing arrays in text files, distinguishing them   . 

A further special case is :Text which specifies   