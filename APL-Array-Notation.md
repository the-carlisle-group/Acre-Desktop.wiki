
_Just noodling around here - based on Phil's comments about rank and depth_

APL array notation (APLAN) provides a way to serialize APL arrays into text files.

APLAN extends standard APL notation by allowing matching parentheses and brackets to spread over multiple lines, imbuing these previously invalid structures with meaning. 

An opening parenthesis signals an increase in depth. A line break or diamond between matching parentheses separates items in a vector (can we say "separates major cells in a rank 1 array?" Same thing?). Consider a nested vector in conventional,
single-line, notation:

~~~
      (1 2 3) (4 5) (6 7 8 9)
~~~

This may be written in APLAN as:

~~~
      ( 1 2 3
        4 5
        6 7 8 9)
~~~ 

The line breaks may be thought of as inserting closing and opening parentheses. 

An opening bracket indicates an increase in rank. A line break or diamond between matching brackets separates major cells in.
Thus a 4 by 7 character matrix may be written as:

~~~
      [
        'Phil'
        'Paul'
        'Kai'
        'Norbert'
      ]
~~~ 

These two concepts may be combined. Consider a vector of matrices: 

~~~
( 
  [1 2
   3 4]
  [5 6
   7 8]
  [9 10 
   11 12] 
)  
~~~

Or a matrix 

~~~
[
  ('Paul'
   'Florida'
  )
  (
  
)
]
~~~


Standard APL syntax is also APLAN. Thus a simple vector:

~~~
1 2 3
~~~

A mixed vector:

~~~
'Paul' 5 'Bob'  
~~~

A deeply nested vector:

~~~
('UK' ('Phil' 'Kai') ( 'US' ('Norbert' 'Steve' 'Paul'))
~~~

Are all valid APLAN. However, the point of APLAN is to make depth easier to 
manage and to provide a new way to increase rank, spreading out the array over multiple lines.

Broken brackets are used to increase rank. A 4 by 7 character matrix:
~~~
[
 'Phil'
 'Paul'
 'Kai'
 'Norbert'
] 
~~~
Broken parentheses increase depth. A 4 item nested array:
~~~
 ('Phil'
  'Paul'
  'Kai'
  'Norbert'
)
~~~

A table may be written as:

~~~
[
'New York' 'NY' 10036
'Key West' 'FL' 33040
'Scranton' 'PA' 18510
'Beverly Hills' 'CA' 90210
]  
~~~

Or:

~~~
[
    (
    'New York' 
    'NY' 
     10036
    )
    (
    'Key West' 
    'FL' 
     33040
    )
    ('Scranton' 
     'PA' 
      18510
    )
    (
     'Beverly Hills' 
     'CA' 
     90210
    )
]
~~~

This example from above:
~~~
('UK' ('Phil' 'Kai') ( 'US' ('Norbert' 'Steve' 'Paul'))
~~~

May be written as:

~~~
(
 'UK'
 (
  'Phil' 
  'Kai'
 ) 
)
(
'US' 
  (
  'Norbert'
  'Bob'
  'Steve'
  )
)
~~~