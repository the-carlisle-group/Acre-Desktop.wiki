## Messages
By default acre writes messages to the session. This can be changed in different ways by settings several session options.

```
        ]acre.cmd args [rows←30 ⋄ ...
```
will return only the first 30 rows of each result to `⎕SE.UCMD`'s result. 

```
        ]acre.cmd args [result←'#.globalname' ⋄ ...
```
will put the entirety of cmd's result and overwrite all subsequent results from `acre.cmds` into `#.globalname` irrespective of "rows".

```
        ]acre.cmd args [messages←'off' ⋄ ...
```
will discard all acre's messages.

```
        ]acre.cmd args [messages←'#.globalname' ⋄ ...
```
will append messages to `#.globalname` unless `#.globalname` is a function which will be called with the massage as argument and will be expected to return a result which will be ignored.

```
        ]acre.cmd args [message←'on' ⋄ ...
```

or anything else directs messages to the session.