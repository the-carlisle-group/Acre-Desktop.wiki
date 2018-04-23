Navigate this page:

* [Overview](#Overview])
  * [Shortcuts](#Shortcuts)
  * [Asking for help](#Asking-for-help)
* [Flags available](#Flags-available)
  * [Messages](#Messages)
  * [Tracking changes](#Tracking-changes)
  * [Define dependencies](#Define-dependencies)

## Overview

All acre commands return a result, and some - when appropriate - print messages to the session. Acre allows you to control this by setting certain flags.

Flags revert to their default before each command so have to be set simultaneously with each command they are intended to affect.

### Shortcuts

All user commands allow to specify as few characters as needed to distinguish it from any other user commands. Since all acre flags start with a different letter you may actually use a single letter. For example, rather than specifying `-help` just `-h` would do as well.

### Asking for help

Although acre supports the default help mechanism of the Dyalog user command interface (One to three question marks to the right of the opening `]`) there is also an `-help` flag available, for example:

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

:construction: The flag `-track` is not yet implemented.

### Define dependencies

:construction: The flag `-dependencies` is not yet implemented.