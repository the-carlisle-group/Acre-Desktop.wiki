
_Just noodling around here - based on Phil's comments about rank and depth_

APL array notation (APLAN) provides a way to serialize APL arrays into text files. In addition,
it provides an easy way to write APL arrays by hand.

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