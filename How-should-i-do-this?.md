# How should i name my script file?
Follow godot style guide and use snake_case for scripts names. Use the node name as base for the script name.  

For example, this is your scene:  
```markdown
* Container
  * Menu
    * NewFolder
    * NewConnection
  * Tree
```

If every node in this scene had a script for your own use, they would be called `container.gd`, `menu.gd`, `new_folder.gd`, `new_connection.gd` and `tree.gd`.  

In cases that two nodes have the same name, you should use the parent name in the name too. For example:  
```markdown
* Container
  * Menu
    * NewFolder
    * NewConnection
  * Tree
    * Menu
```

The node from path `Container/Menu` would be called `menu.gd`.  
The node from path `Container/Tree/Menu` would be called `tree_menu.gd`.  