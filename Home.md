Welcome to the py-boring-stuff wiki!

## Map Project
One use case of this project is to map the objects within Python library.  Once mapped, a class diagram (using Plantuml) is created to the hierarchy of objects and methods/properties.

The original implementation used regular expressions to parse Python source code.  
`python -m boring_stuff.projects.map path/to/project /tmp/class_diagram.plantuml`

The second implmentation uses inspect on installed libraries.
`python -m boring_stuff.projects.map_with_inspect boring_stuff --output /tmp/class_diagram.plantuml`