APL array notation (APLAN) provides a way to specify APL arrays similar to JSON.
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

