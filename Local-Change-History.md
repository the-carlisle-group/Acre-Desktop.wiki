Acre Desktop maintains a **local change history**, independently of any source code management system (SCM), like Git, that you may be using. Every time you fix a function or other item, Acre Desktop not only writes the new version of the item to the corresponding text file, but also archives the existing version, building up a history of versions for every item that you change. This local change history is accessed using the Acre Desktop commands **Undo** and **Redo**, as well as **Restore**. The local change history is part of the project.

In a typical programming session, it is easy to modify a function 100 times before doing a commit in whatever SCM system you are using. Once you decide to commit, your SCM system will be updated with the most recent local change, and that is all it will know about - it has no idea about previous 99 changes. 

At some point, simply for space, and possibly for performance, it is necessary to purge the local change history. You may decide to do this regularly, every time you do a commit in your SCM system, or from time to time if the history files grow large. The process can be automated in conjunction with your SCM system.

