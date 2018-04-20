Acre desktop is designed to offer as few commands as possible. Those commands should suffice for 90% of your work.

However, sometimes you will have the need for additional features. Those are available via the `run` function which is available as `⎕se.acre.run` once any acre user command is executed, forcing acre to be loaded into `⎕SE`.

## Version number

To get acre's current version number:

```
      'getversion'⎕SE.acre.run ''
 Acre  4.2.0  2018-04-04 
```

## Name of a change file

If you are in need for the name of a change file:

```
      'changefile'⎕SE.acre.run #.Foo.Whatever
```

The right argument must be the fully qualified name of any object (function, operator, variables, class, interface, scripted namespace) in the current namespace. 

The result is the fully qualified name of the change file which lives inside the folder `.acre/changes` but only when the acre config file carries `KeepHistory←'On'`