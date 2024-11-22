A scope serves two purposes:
+ determine the reach of the variables declared within it.
+ represent a sequential organization of code statements.

There is always a 'file' scope.<br>
Sub scopes are defined into it when using block statements `if`, `while`, `repeat`... or by defining `named` or `anonymous` scopes using the `{ }` syntax.

Named scopes are called 'namespaces' on other languages.

## Scope statements
* `{ }` anonymous scope
* `if ≠ 0 { } == 0 { }`
* `while ≠ 0 { }`
* `repeat 5 { }`
* `repeat laps 3, segments 2 { }`
* `for array, item { filter: ≠ 0, }`

## Extern keyword
For referencing a variable that is still not known in the current file/scope, the `extern` keyword can be used to specify the type and name of the variable that maybe found in latter steps in the compilation. This will link the variable to that reference when the final code is compiled, as opposed to creating a new variable inside the current file.

In the case of code running in interpreted mode, this can be used to specify global variables that the user knows will be available at runtime.