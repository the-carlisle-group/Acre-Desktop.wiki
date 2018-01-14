APL array notation (APLAN) provides a way to serialize APL arrays into text files. In addition, it is designed to 
be embedded in code, that is it _is_ code, and thus could be built into a future version of the APL interpreter. 

APLAN extends standard APL notation by allowing matching parentheses and brackets to spread over multiple lines, imbuing this previously invalid syntax with meaning. Brackets may delimit arrays or namespaces. Within brackets, line breaks delimit major cells of an array or the names of a namespace. Within parentheses line breaks delimit the items of a vector, or more formally, the disclose of major cells. Furthermore, simple scalars are implicitly raveled and treated as 1-item vectors. 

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
That is, a rank 3 array is a matrix of rank 2 arrays, and thus starts and ends with 2 brackets. A rank 4 array is a matrix of cubes, and thus begins with 3 open brackets. A rank n array begins with n-1 open brackets, and closes with n-1 closing brackets.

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
