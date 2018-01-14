
APL array notation (APLAN) provides a way to serialize APL arrays into text files. In addition, it is designed to 
be embedded in code, that is it _is_ code, and thus could be built into a future version of the APL interpreter. 

The design goal of APLAN is to make it possible to represent any arbitrary array, but with a focus on  making it easy to specify the most common types of arrays, lists and matrices, with no special symbols, and a minimum of syntax. Executable APL code is strictly prohibited in APLAN.

APLAN extends standard APL notation by allowing matching parentheses and brackets to spread over multiple lines, imbuing this previously invalid syntax with meaning. Within brackets, line breaks delimit major cells, and within parentheses line breaks delimit the disclose of major cells. Furthermore, simple scalars are implicitly raveled and treated as 1-item vectors. 

If follows that APLAN only represents arrays of rank 2 or more, or rank 1 arrays that have depth greater than 2. This means that simple scalars and simple vectors are always represented in traditional APL.

An array is specified by listing out its major cells (sub-arrays) recursively. 

Traditional APL literals are valid in an APLAN array, but APLAN is not traditional APL. APLAN is integrated with traditional APL in that any sub-array of an APLAN array may be traditional APL, and vice versa. In other words, APL array notation and APLAN notation can be mixed and matched.  

If an array or sub array can be represented in traditional APL as a literal, it may and usually should be.  

A vector of numeric vectors is easy in APL:
~~~
(1 2 3)  (4 5)  (6 7 8 9)
~~~
But if lengthy, may be more readable in APLAN:
~~~
      (1 2 3
       4 5
       6 7 8 9)
~~~
The line breaks separate the major cells of the 3-item vector. Note that there is an implicit enclose of each item.

A vector of character vectors is easy in APL:
~~~
      'Paul' 'Phil' 'Norbert'
~~~
But if lengthy, may be more readable and maintainable in APLAN:
~~~
      ('Paul'
       'Phil'
       'Norbert')
~~~
A one item vector of character vectors is not possible in APL without a function, but in APLAN is:
~~~
      ('Joe'
      )
~~~
Deeply nested vectors may be done in APL:
~~~
      ('US' ('Norbert' 'Paul')) (('UK') ('Phil' 'Kai'))
~~~
or in APLAN:
~~~
   
      (('US'
        'Norbert' 'Paul')
      ('UK'
        'Phil' 'Kai'))

~~~
A matrix has no literal representation in APL, and must be done in APLAN: 
~~~
      [1 2 3
       3 4 5
       7 8 9]
~~~
The major cells (rows) may be any type of vector:
~~~
      ['Phil' 1
       'Paul' 2
       'Norbert' 3] 
~~~
A cube is a matrix of matrices and thus:
~~~
      [[1 2
        3 4] 
       [5 6
        7 8]]
~~~
That is, a rank 3 array is a matrix of rank 2 arrays, and thus starts and ends with 2 brackets. A rank 4 array is a matrix of cubes, and thus begins with 3 open brackets. A rank n array begins with n-1 open brackets.

Any rank n array may be written as a vector of rank n-1 arrays by replacing the outer brackets with parentheses. Thus the above cube may be converted to a vector of matrices:

~~~
      ([1 2
        3 4]  
       [5 6
        7 8])
~~~
In fact, the parentheses are redundant if we remove the line breaks between the major cells:  

       [1 2
        3 4][5 6
             7 8]

because strand notation applies to APLAN arrays, just as it does to traditional APL arrays. Consider the matrix:
~~~
      [1 2
       3 4]
~~~
and the vector of character strings. 
~~~
      ('Kai'
       'Phil'
       'Norbert')
~~~
We may place these side by side, using strand notation to create a two-item vector:
~~~
      [1 2
       3 4]('Kai'
       'Phil'
       'Norbert')
~~~

or using diamonds:

~~~
      [1 2⋄3 4]('Kai'⋄'Phil'⋄'Norbert')
~~~

Of course once we put the vector of vectors on one physical line there is no reason to not make it a traditional APL array:

~~~
      [1 2⋄3 4]('Kai' 'Phil' 'Norbert')
~~~

Notice there is no line break between the closing bracket and the opening parenthesis. We could eliminate the strand notation and create a single APLAN array by enclosing the entire array in parenthesis and adding a line break between the two major cells: 

~~~
      ([1 2⋄3 4] ⋄ ('Kai' 'Phil' 'Norbert'))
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
[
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
Each cube may be though of as a list of 3 matrices, each with shape 4 5. We could carry this further for vectors and scalars, but the matrix is the sweet spot in terms of thinking of multidimensional arrays paper in APLAN.
