**New in unreleased version**

Code completion (invoked via `CTRL-Space` or `CMD-Space`) attempts to provide help at certain places of the puppet files.

After `inherits`, `require` or `include` keywords a list of known puppet classes is provided.
The first invokation provides just classes from current project, repeated invocation from all open projects.
![completion inherits](completion-inherits.png)

Invoking code completion after typing `$` (or `${` within string literals) will suggest all known variables, either from current file or other files in the same project.
 Repeated invokation again suggests variables from all open projects.
![completion variable](completion-variable.png)

Within the class body, simple completion for functions is provided.
![completion function](completion-function.png)

If the project provides custom resource types, these are also suggested in code completion.
When selected the resource is inserted along with any mandatory parameters.
![completion define](complete-define.png)

![define expanded](define-expanded.png)

