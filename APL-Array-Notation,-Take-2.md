_In the following discussion, assume that bracket indexing does not exist, or does not conflict._
_Line break notation for rank 2 and greater arrays might need to be forced to avoid conflict when paring APLAN_
_inside APL code._

Parentheses and brackets are used to delimit arrays.

Parentheses delimit arrays of rank 1 or less, brackets delimit arrays of rank 2 or more. Simple scalars require no delimiters.

An array is composed of its major cells. To define an array, we define its major cells, listing them out in order.
The major cells are of course arrays themselves, and must be defined in turn, by listing out their major cells.  

Consider the vector 1 2 3. Its rank is 1, so we start with an opening parenthesis.
The vector's major cells are the simple scalars 1, 2, and 3, so we list them out, and finish with a closing parenthesis:

~~~
     (1 2 3)
~~~

Consider a vector of vectors. We start with parentheses as we have a vector. 
Each major cell is itself a vector, and so is grouped by parentheses, (the
required level of nesting is achieved via juxtaposition):

~~~
  ((1 2 3) (4 5) (6 7 8 9))
~~~

Consider a matrix. The rank is 2, so the outer boundary is defined by brackets. Each major cell is a vector, so they are grouped with parentheses:

~~~
  [(1 2 3) (4 5 6) ( 7 8 9)]
~~~ 

Consider a cube. The rank is 3, so the outer boundary is defined by brackets. The major cells are matrices, and thus are surrounded by brackets as well:

~~~
      [[(1 2) (3 4)][(5 6)(7 8)]]
~~~

Thus we may say that parentheses and brackets delimit the major cells of an array.

Line breaks may be used in place of parentheses (but not brackets) to delimit _simple_ major cells. Thus the vector of vectors, the matrix, and the cube above may be written as:

~~~
      (1 2 3 ⋄ 4 5 ⋄ 6 7 8 9)

      [1 2 3 ⋄ 4 5 6 ⋄ 7 8 9]

      [[1 2 ⋄ 3 4][5 6 ⋄ 7 8]]
~~~

Or as:

~~~
      ( 1 2 3
        4 5
        6 7 8 9) 

      [ 1 2 3
        4 5 6
        7 8 9 ]

      [[1 2
        3 4]
       [5 6
       7 8]]
~~~

For character vectors, quotes take the place of parentheses for grouping. A vector of character vectors is:

~~~
('Paul' 'Phil' 'Norbert')
~~~

Using line break notation, long vectors of char vectors may written with a minimum of fuss:

~~~
  ('Paul'
  'Phil'
  'Norbert')
~~~

Consider the following vector:

~~~
      (2 3⍴⍳6) 5 (1 2 3)
┌→──────────────────┐
│ ┌→────┐   ┌→────┐ │
│ ↓0 1 2│ 5 │1 2 3│ │
│ │3 4 5│   └~────┘ │
│ └~────┘           │
└∊──────────────────┘
~~~

This is defined as:

~~~
 ([(0 1 2)(3 4 5)] 5 (1 2 3))
~~~
 
One item vectors may be defined as:

~~~
     (5 ⋄)

     ('Paul' ⋄ )

     ([(1 2) (3 4)] ⋄ )
~~~

This is basically forcing a ravel enclose. 

A one column numeric numeric matrix is:

~~~
[1 2 3]
~~~

A one row numeric matrix is:

~~~
[ 1 2 3 ⋄ ]
~~~

A 3 by 7 character matrix is:

~~~
['Paul' 'Phil' 'Norbert']
~~~

A one column matrix of character vectors is:

~~~
[('Paul' ⋄) ('Phil' ⋄) ('Norbert' ⋄)
~~~

An array of rank 2 or greater can be turned into a vector of its major cells by replacing its outer brackets with 
parentheses. A cube:

~~~
[[(1 2) (3 4)][(5 6) (7 8)]]
~~~

converted to a vector of matrices:

~~~
([(1 2) (3 4)][(5 6) (7 8)])
~~~

## Building an Array in APLAN, Step by Step

1. Determine the rank of the array. 

If 0, put down the value. And if the last cell, close paren.

If greater than or equal to 2, open a bracket. 
If equal to 1, open a parenthesis. 


If the last 

2. Consider the first sub-array or major cell. Go back to step 1.


