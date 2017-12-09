A project may be instantiated (opened or loaded) in any namespace, at any depth, including the root.
However, no project may be instantiated under another project. This means that in practice,
one should avoid root projects(a project space of '#'), as a root project precludes opening
any additional projects.

There is not much reason to instantiate projects very deeply in a namespace heirarchy either.
Projects are best instantiated under a company namespace, to avoid name conflicts, and
to allow  


For example, if your company is named Acme Software, and you have three projects, Utilities, 

#.Acme 





