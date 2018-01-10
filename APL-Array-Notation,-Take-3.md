_Excluding (for now) empty arrays and gratuitously nested arrays._

APL array notation (APLAN) provides a way to serialize APL arrays into text files. In addition, it is designed to 
be embedded in code, that is it _is_ code, and thus could be built into a future version of the APL interpreter. 

The design goal of APLAN is to make it possible to represent any arbitrary array, but with a focus on  making it easy to specify the most common types of arrays, lists and matrices, with no special symbols, and a minimum of syntax. Executable APL code is strictly prohibited in APLAN.

APLAN extends standard APL notation by allowing matching parentheses and brackets to spread over multiple lines, imbuing this previously invalid syntax with meaning.

Traditional APL literals are valid APLAN, but APLAN is not traditional APL. APLAN is integrated with traditional APL in that any sub-array of an APLAN array may be traditional APL, and vice versa. In other words, APL array notation and APLAN notation can be mixed and matched.    
 
APLAN can be summed up in 3 rules: line breaks delimit major cells, parentheses delimit vectors, and brackets delimit matrices.
 
An array is specified by listing out its major cells (sub-arrays) recursively.

If an array or sub array can be represented in traditional APL as a literal, it may and usually should be.  

The scalar 5, easily represented in APL:
~~~  
      5
~~~
The one-item vector 5, not easily represented in APL (without a function) in APLAN is:
~~~
     (5
      )
~~~
The a simple numeric vector is easy in APL:
~~~
     1 2 3
~~~
But could (not to great advantage) be written in APLAN as:
~~~
      (1
       2
       3)
~~~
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
A simple character vector is easy APL:
~~~
'Joe'
~~~
But could, again to no advantage, be written in APLAN as:
~~~
      ('J'
       'o'
       'e')
~~~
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
In this case the major cells (the rows) are easily represented in APL. The rows of common table structures are also best represented in APL:
~~~
      ['Phil' 1
       'Paul' 2
      'Norbert' 3] 
~~~
Note that we can also represent each major cell (each row) in APLAN, increasing verbosity, but in some cases possibly gaining readability:
~~~
      [('Phil'
         1)
      ('Paul'
        2)
      ('Norbert'
        3)]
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



  