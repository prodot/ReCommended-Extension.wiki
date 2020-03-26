Analyzes whether the `async`/`await` keywords are redundant.

## Analyzer

Highlights the `async`, `await` keywords as well as the corresponding `ConfigureAwait(...)` expression when available, if all following conditions are true:

- the `await` expression is the _single_ `await` expression in the method
- the _awaited_ expression is the last expression in the method (local functions declared at the end of the method do not count as _last_)
- if the type of the _awaited_ expression matches exactly the return type of the method (`Task<T>` and `ValueTask<T>` are not covariant)

## Applies to

- methods
- lambda expressions
- anonymous methods
- local functions

:bulb: The quick-fix is available to remove `async`, `await` as well as the corresponding `ConfigureAwait(...)` expression when avaiable.

## Note

- The quick-fix inserts the `return` statement when non-expression-bodied methods are used.
- The quick-fix also add the `[NotNull]` annotations (methods only) if all following conditions are true:
  - annotations are active
  - the nullable annotation context is not enabled
  - the method return type is `Task` or `Task<T>`
  - the method is non-overriding or implementing interface method

:bulb: The analyzer can be deactivated in the ReSharper Options dialog.
