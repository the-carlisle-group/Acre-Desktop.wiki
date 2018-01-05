APL array notation (APLAN) provides a way to serialize APL arrays into text files.

The design goal of APLAN is to make it possible to represent any arbitrary array, but to make it easy to specify the most common types of arrays, lists and matrices, with no special symbols, and a minimum of syntax. Executable APL code is strictly prohibited.

APLAN extends standard APL notation by allowing matching parentheses and brackets to spread over multiple lines, imbuing these previously invalid structures with meaning. 


Vectors, or arrays of rank 1, may be defined by juxtaposition as is normal in APL:

~~~
   'Phil' 'Paul' 'Bob'
~~~

or explicitly by matching parenthesis broken over multiple lines:

~~~
 ('Paul'
  'Bob'
  'Phil')
~~~

Each line break inside matching parenthesis separates the items of the array. This may be thought of as strand
notation over multiple lines, where each line break is a pair of closing and opening parentheses. 

Matrices, or arrays of rank 2, must be defined explicitly by matching brackets broken over two or more lines:

~~~
[ 1 2 
  3 4
  5 6 ]  
~~~

Each line break inside matching brackets separates the rows of the matrix. 

Higher rank arrays are also explicitly defined extending the matrix notation. For example a 2 by 2 by 2 cube:

~~~
[[1 2   
  3 4]
  [5 6
   7 8]]
~~~

In all of these cases we may formally say that line breaks separate the major cells of the array defined by the closest pair of enclosing parentheses or brackets.

A rank n array starts with n-1 open brackets, and ends with n-1 closing brackets. Thus a rank 1 array starts 
with zero brackets.

Brackets indicate an increase in rank, parentheses generally an increase in depth. Brackets and parenthesis can be combined
to represent any array. Consider the following matrix:

~~~
      2 2 ⍴'Paul' (3 3⍴⍳9) 0 ('Phil' 'Kai') 
┌→────────────────────────┐
↓ ┌→───┐ ┌→────┐          │
│ │Paul│ ↓0 1 2│          │
│ └────┘ │3 4 5│          │
│        │6 7 8│          │
│        └~────┘          │
│        ┌→─────────────┐ │
│ 0      │ ┌→───┐ ┌→──┐ │ │
│        │ │Phil│ │Kai│ │ │
│        │ └────┘ └───┘ │ │
│        └∊─────────────┘ │
└∊────────────────────────┘
~~~

This may be written in APLAN as:

~~~
     [ 
      ('Paul'
        [0 1 2
         3 4 5
         6 7 8]
      )
        (0
         ('Kai'
          'Phil'
         )
      )
     ]
~~~ 

## Edge Conditions
Empty arrays and deep, zero-rank items require special care to specify. These cases are handled by reshape and 
enclose primitives respectively.  
