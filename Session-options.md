All acre commands return a result, and some - when appropriate - print messages to the session. Acre allows you to control this by setting certain options.  They are set by assignment between diamonds after a left bracket following the command and its arguments, for example:
```
]acre.Projects   [ {option1}←''{value}'' ⋄ {option2}←''{anotherValue}'' ]'
```

Values subsist for the duration of the session or until set again.

## Messages
By default acre writes messages - if any - to the session. This can be changed in different ways by setting the `messages` option.
```
        ]acre.cmd args [messages←'off' ⋄ ...
```
will discard all acre's messages.
```
        ]acre.cmd args [messages←'#.myMessage' ⋄ ...
```
will append messages to `#.myMessage` unless `#.myMessage` is a function which will be called with the message as argument and will be expected to return a result which will be ignored.
```
        ]acre.cmd args [messages←'on' ⋄ ...
```
or anything else directs messages to the session.

## Rows and Result
By default, acre commands return their results via `⎕SE.UCMD`. As with any other user command the result can be intercepted by assignment:
```
        ]a←command args
```
Acre adds two options to control this more precisely - particularly useful for commands that return large amounts of data.
```
        ]acre.cmd args [rows←30 ⋄ ...
```
will return only the first 30 rows (or any other number) of each result to `⎕SE.UCMD`'s result and thence to the session or an intercept.
```
        ]acre.cmd args [rows←⍬ ⋄ ...
```
will return the entire result.
```
        ]acre.cmd args [result←'#.myResult' ⋄ ...
```
will put the command's entire result and overwrite all subsequent results from acre commands into `#.myResult` irrespective of the current setting of `rows`.`
```
        ]acre.cmd args[result←'' ⋄ ...
```
will cease to control the destination of the command's result.