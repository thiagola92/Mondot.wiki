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

# How should i set the Rect property?
**You shouldn't!**  
Manually settings sizes can bring many problems depending of the user screen, instead try using containers/layout/size flags.  

### Containers
Godot gives you so many containers to create the base for your interface and you should study them.  

![Godot containers](https://i.imgur.com/PS69u19.png)

### Layout
Control nodes can have Layout presets to help you configure your window.  

![Layout presets](https://i.imgur.com/bR6eQIY.png)

### Size Flags
Normally horizontal & vertical flags are enough, but you can use ratio where you need not proportional sizes.  

![Size flags](https://i.imgur.com/MEjfOiC.png)