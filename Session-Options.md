Navigate this page:

* [Overview](#overview)
  * [Shortcuts](#shortcuts)
  * [Asking for help](#asking-for-help)
* [Flags available](#flags-available)
  * [Messages](#messages)
  * [Tracking changes](#tracking-changes)
  * [Controlling dependencies](#controlling-dependencies)

## Overview

All acre commands return a result, and some - when appropriate - print messages to the session. Acre allows you to control this by setting certain flags.

Flags revert to their default before each command so have to be set simultaneously with each command they are intended to affect.

### Shortcuts

Dyalog user commands allow to specify as few characters as needed to distinguish it from any other user commands. The same holds true for options and flags. Since all acre flags start with a different letter you may actually use a single letter. For example, rather than specifying `-help` just `-h` would do as well.

### Asking for help

Although acre supports the default help mechanism of the Dyalog user command interface (One to three question marks to the right of the opening `]` or `-?` at the end of a user command from version 17.0 onwards) there is also a `-help` flag available, for example:

```
]acre.CreateProject -help
```

## Flags available

### Messages
By default acre writes messages - if any - to the session. This can be changed in different ways by setting `-messages` flag.

* Discard all acre's messages:

  ```
        ]acre.cmd args -messages='off'
  ```

* Collect messages on global variable `#.myMessage`:

  ```
        ]acre.cmd args -messages='#.myMessage'
  ```

* Pass message to a function:

  ```
        ]acre.cmd args -messages='#.myFunction'
  ```

  The function will be called with the message as argument and will be expected to return a result which will be ignored.

### Tracking changes

The [OpenProject](https://github.com/the-carlisle-group/Acre-Desktop/wiki/Command-Reference#openproject) command accepts the `-track` flag which is "on" by default. The only relevance in using this is to set it `off` as
```
      ]OpenProject path/ [#.target] -track=off
```
The code will be loaded as usual but changes to it via the editor will not be saved to the project and acre commands will not recognise the ProjectSpace as containing an open project. 

The `-track` modifier may also be specified in the entries of the `Open←` configuration parameter 
```
   Open←'ProjectA' 'ProjectB/ -track=off'
```
The dependencies of a project that is not tracked will _not_ be tracked however specified.

### Controlling dependencies

The [OpenProject](https://github.com/the-carlisle-group/Acre-Desktop/wiki/Command-Reference#openproject) command accepts the `-dependencies` flag which is `on` by default. The only relevance in using this is to set it `off` as
```
      ]OpenProject path/ [#.target] -dependencies=off
```
The code will be loaded as usual but the `Open←` configuration parameter will be ignored. The `-dependencies` modifier has no effect on the `-track` modifier.

The `-dependencies` modifier may also be specified in the entries of the `Open←` configuration parameter 
```
   Open←'ProjectA' 'ProjectB/ -dependencies=off'
```