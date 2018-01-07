APL array notation (APLAN) provides a way to serialize APL arrays into text files.

The design goal of APLAN is to make it possible to represent any arbitrary array, but to make it easy to specify the most common types of arrays, lists and matrices, with no special symbols, and a minimum of syntax. Executable APL code is strictly prohibited.

APLAN extends standard APL notation by allowing matching parentheses and brackets to spread over multiple lines, imbuing this previously invalid syntax with meaning. 

Vectors, or arrays of rank 1, may be defined by juxtaposition as is normal in APL:

~~~
   'Phil' 'Paul' 'Bob'
~~~

or explicitly by matching parentheses broken over multiple lines:

~~~
 ('Paul'
  'Bob'
  'Phil')
~~~

Each line break inside matching parenthesis separates the items of the array. This may be thought of as strand
notation over multiple lines, where each line break is a pair of closing and opening parentheses. 

Matrices, or arrays of rank 2, must be defined explicitly by matching brackets broken over two or more lines.
A 2 by 3 numeric matrix is:

~~~
[ 1 2 
  3 4
  5 6 ]  
~~~

And a 3 by 7 character matrix is:

~~~
[ 'Paul'
  'Kai'
  'Norbert'
]
~~~

Each line break inside matching brackets separates the rows of the matrix. 

Higher rank arrays are also explicitly defined, by extending the matrix notation. For example a 2 by 2 by 2 cube:

~~~
[[1 2   
  3 4]
  [5 6
   7 8]]
~~~

In all of these cases we may formally say that line breaks separate the major cells of the array defined by the closest pair of enclosing parentheses or brackets.

A rank n array starts with n-1 open brackets, and ends with n-1 closing brackets. Thus a rank 1 array starts 
with zero brackets.

Brackets indicate an increase in rank, parentheses generally an increase in depth. Brackets and parentheses can be combined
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

Blank lines and white space before or after a parenthesis or bracket are ignored. Thus the following are all equivalent:

~~~
[1 2 3
 2 3 3]

[
 1 2 3
 4 5 6
]

[ 

  1 2 3
  3 4 6

]
~~~

## Common Structures
The most common structures for arrays that tend to be permanent, saved as part of the source code, are lists and matrices.  Long lists can conveniently be spread over multiple lines for easy readability:

~~~
     ('California'
      'New York'
      'Pennsylvania'
      'Florida')
~~~
 
Tables that a not too wide may specified as one row per line: 

~~~
     [
         100 'Continue'
         101 'Switching Protocols'
         200 'OK'
         201 'Created'
         202 'Accepted'
         203 'Non-Authoritative Information'
         204 'No Content'
         205 'Reset Content'
     ]
~~~

## Tips and Tricks 
A one-item vector is defined by breaking parentheses over two lines: 

~~~
      (5 
      )
~~~

and a shape 1, depth 2, vector of characters is:

~~~
     ('Paul'
     )
~~~

A matrix with one column containing character strings is thus:

~~~
      [ 
        ('Paul'
        )
        ('Phil'
        )
        ('Norbert'
        ) 
      ]
~~~


## Edge Conditions
Empty arrays and gratuitously enclosed items require special care to specify. These cases are handled by the reshape and 
enclose primitives respectively.

## Namespaces

A namespace:
~~~
[
 FirstName←'Paul'
 LastName←'Mansour'
 City←'Key West'
 State←'FL'
]
~~~

A vector of namespaces:
~~~
([
 FirstName←'Paul'
 LastName←'Mansour'
 City←'Key West'
 State←'FL'
]
([
 FirstName←'Norbert'
 LastName←'Jurkiewicz'
 City←'Austin'
 State←'TX'
])
~~~

A namespace of namespaces:

~~~
[ Paul←[
        FirstName←'Paul'
        LastName←'Mansour' 
        City←'Key West'
        State←'FL'
       ]

  Norbert←[
           FirstName←'Norbert'
           LastName←'Jurkiewicz'
           City←'Austin'
           State←'TX'
          ]
]
~~~
## More on Multidimensional Arrays
A list of scalars makes a vector. The scalars are the **sub-arrays** from which the vector is built. We call these sub-arrays **cells** for short, though it might help to think of them as building blocks or components. Because scalars have zero rank, the scalars are called the rank-0 cells of the vector. Because the scalars are the largest component (and only component, in this case), we also call the scalars the **major** cells of the vector.

A list of vectors makes a matrix, where each vector is a row. The vectors are the cells from which the matrix is built. Because vectors have a rank of 1, the vectors are called the rank-1 cells of the matrix. Because the vectors are the largest cells from which the matrix is built, we also call the vectors the major cells of the matrix.

A list of matrices makes a cube, or a 3-d array, where each matrix is a slice. The matrices are the cells from which the cube is built. Because matrices have a rank of 2, the matrices are called the rank-2 cells of the cube. Because the matrices are the largest cells from which the cube is built, we also call the vectors the major cells of the matrix.

Building a new array from arrays of rank n, produces an array of rank n+1.

You can see the pattern, which continues on for rank 4 arrays and beyond. The major cells of an array are always 1 rank less than the array itself, and thus always the largest (in terms of rank) sub array. 

Consider the 4 dimensional array:

~~~
      a←{⍵⍴⍳×/⍵}2 3 4 5
       
~~~

The shape and rank of the array:
      
~~~
      ⍴a
2 3 4 5
      ⍴⍴a
4
~~~

It is useful to read the shape of an array by taking each dimension in turn, and applying it to the remaining dimnensions.
Thus  array a is 2 , 3x4x5 cubes, or 6 4×5 matrices, or 24 vectors of length 5, or simply 120 scalars. 

or, array is 2, 3×4×5 cubes, which in turn are 3 4×5 matrices, which in turn are 4 vectors of length 5, which in turn are 5 scalars.

The major cells of a are two cubes, the major cells of which are 3 matrices, the major cells of which are 4 vectors, the major cells of which are 5 scalars. 

We know that the major cells are cubes with shape 3 4 5. We can think of the whole array as a list of 2 of these cubes.
Each cube may be though of as a list of 3 matrices, each with shape 4 5. We could carry this further for vectors and scalars, but the matrix is the sweet spot in terms od thinking of multidimentional arrays on two dimenensinoak paper in APLAN.

We know we have two cubes, each with 3 matrices, so we must have 6 matrices to represent. The first matrix
in APLAN is:

~~~
      [
       1  2  3  4  5
       6  7  8  9 10 
       11 12 13 14 15
       16 17 18 19 20
      ]
~~~

Let's abbreviate the four rows of numbers inside the brackets as m1. Thus the first matrix is:

~~~
      [m1
         ]
~~~

and the first 3 matrices are:

~~~
      [m1
         ]
      [m2
         ]
      [m3
         ] 
~~~
This is just  we have the line breaks, separating the major cells,  Thus, to make the above a single, 3 dimensional array
we add surrounding brackets:

~~~
     [
       [m1
         ]
       [m2
         ]
       [m3
         ]
      ] 
~~~

But we need another one of these, made with m4 m5 and m6:

~~~
     [
       [m1
         ]
       [m2
         ]
       [m3
         ]
      ] 

      [
       [m4
         ]
       [m5
         ]
       [m6
         ]
      ] 

~~~

Now we have two cubes, but they need to part of a single four dimensional array, so we add a surrounding pair of brackets
again:

~~~
    [
     [
       [m1
         ]             
       [m2
         ]
       [m3
         ]
      ] 
                      <--- this line break separates the major cells, the two cubes, of a.
      [
       [m4
         ]
       [m5
         ]
       [m6
         ]
      ] 
   ]
~~~



