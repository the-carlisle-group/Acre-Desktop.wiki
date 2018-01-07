Parentheses and brackets are used to delimit arrays.

Parentheses delimit arrays of rank 1 or less, brackets delimit arrays of rank 2 or more.

An array is composed of its major cells. To define an array, we define its major cells, listing them out in order.
The major cells are of course arrays themselves, and must be defined in turn, by listing out their major cells.  

Consider a scalar, its rank is 0. Therefore it is delimited by parentheses:

~~~
     (5)
~~~

For scalars we may drop the parentheses, so we have just:

~~~
     5
~~~

Consider the vector 1 2 3. Its rank is 1, so again we start with parentheses.
The vector's major cells are the scalars 1, 2, and 3, so we may write:

~~~
     (1 2 3)
~~~

Consider a vector of vectors. We start with parentheses as we have a vector. All of the major cells are vectors as well, and so are grouped by parentheses. (This last sentence is not correct. What is going on here? Some implicit nesting?)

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

Line breaks may be used in place of parentheses to delimit _simple_ major cells. Thus the vector of vectors, the matrix, and the cube above may be written as:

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
~~~

This is basically forcing a ravel enclose.
