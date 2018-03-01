All acre commands return a result, and some - when appropriate - print messages to the session. Acre allows you to control this by setting certain options.  They are set by assignment between diamonds after a left bracket following the command and its arguments, for example:
```
]acre.Projects   [ {option1}←''{value}'' ⋄ {option2}←''{anotherValue}'' ]'
```

Values revert to their default before each command so have to be set simultaneously with each command they are intended to affect.

## Messages
By default acre writes messages - if any - to the session. This can be changed in different ways by setting the `messages` option.

* Discard all acre's messages:
  ```
        ]acre.cmd args [messages←'off' ⋄ ...
  ```

* Collect messages on global variable `#.myMessage`:
  ```
        ]acre.cmd args [messages←'#.myMessage' ⋄ ...
  ```
* Pass message to a function:
  ```
        ]acre.cmd args [messages←'#.myFunction' ⋄ ...
  ```
  The function will be called with the message as argument and will be expected to return a result which will be ignored.

## Rows and Result
By default, acre commands return their results via `⎕SE.UCMD`. As with any other user command the result can be intercepted by assignment:
```
        ]a←command args
```
Acre adds two options to control this more precisely - particularly useful for commands that return large amounts of data.

* Restrict number of rows returned
   ```
        ]acre.cmd args [rows←30 ⋄ ...
   ```
   will return only the first 30 rows (or any other number) of each result to `⎕SE.UCMD`'s result and thence to the session or an intercept.

* Assign result to a variable
  ```
        ]acre.cmd args [result←'#.myResult' ⋄ ...
  ```
This will overwrite `#.myResult` with the entire result irrespective of the current setting of `rows`.`