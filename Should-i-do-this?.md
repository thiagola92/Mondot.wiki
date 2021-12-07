# Should i transform this in a scene?

* If is a window, yes.
  * Doesn't matter the size.
* If is not a container, no.
  * Don't create unnecessary containers to escape this rule.
* If your container doesn't have childs, no.
  * A container alone doesn't need a scene.
* If your container have one child, no.
  * Check if you even need the container.
* Else, maybe
  * Validate yourself if the scope is big/complex enough that needs a scene.

# Should i attach my script here?
The script should be the closest from the nodes that it use.  

* If the script reference any parent node, no.
  * Don't access parent with `get_node("..")` or `$".."`, move your script to the parent.
* If you can move the script to a child without breaking the rule above, no.
  * In others words, always try to move you script down in the tree.

# Should i declare the variable type?
Variable types do make code much more noisy to read, so i prefer to use only when needed. 

* If the variable can have more than one type, no.
  * For example: Could be a **dictionary** or **null**
* If is a function argument, yes.
  * Who is calling the function should know the type you are expecting without looking inside the function.
* If is a function local variable, no.
  * Inside the function scope you can deduce the variable type from the expression or functions returns.
    * This is why your functions should be small. Would to be to hard to deduce type in big functions.

# Should i access properties from others scene?
No, use methods from the other scene root node.