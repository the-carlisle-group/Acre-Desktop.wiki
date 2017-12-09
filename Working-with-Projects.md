## Copying a project
To copy a project, load it and create a new project:
~~~
]LoadProject c:/MyProject #.CopyOfMyProject
]CreateProject c:/CopyOfMyProject #.CopyOfMyProject  
~~~

Alternatively, you can copy the project folder in the operating system. In this case you will need
to edit the acreconfig.txt if you want to change the change the project name and the project space.

## Combining Projects
To combine two or more projects, Oopen all of the desired projects under a single namespace, and then 
create a new project from this namespace:
~~~
]OpenProject c:/project1 #.Combined.Project1
]OpenProject c:/project2 #.Combined.Project2
]OpenProject c:/project3 #.Combined.Project3
]CreateProject c:/combined #.Combined  
~~~

## Organizing Projects
A project may be instantiated (opened or loaded) in any namespace, at any depth, including the root namespace, #.
However, no project may be instantiated under another project. This means that in practice,
one should avoid root projects, as a root project precludes opening
any additional project.

There is not much reason to instantiate projects very deeply in a namespace hierarchy either.

If you only have one project, and it's name is likely to be unique, then it may be instantiated
directly under the root. For example:

~~~
#.Rumba
~~~

If you are likely to have multiple projects, or if your project names are not distintive,
then it is better to instantiate all of your projects one level down, under a common namespace.
It is customary to use your company name. For example:

~~~
#.CarlisleGroup.Utilities
#.CarlisleGroup.Rumba
#.CarlisleGroup.FlipDB 
~~~
A large company might introduce another level in the hierarchy to organize projects by department.

It is a good idea to organize your projects on disk in they same way; mimic the namespace hierarchy
in your folder hierarchy.

## Cross Project Calls

## Relocateable


