If known at some point that `x` is not `null`, highlight the null-forgiving operator (`!`) or the assertion as redundant:

- `x!`
- `Debug.Assert(x != null)`
- `Contract.Assert(x != null)`
- `.AssertNotNull(x)`*

:bulb: The context action is always available to remove the null-forgiving operator or the assertion.

:exclamation: **Spotting all cases where the null-forgiving operator (`!`) is really redundant is not a trivial task. Please report when removing the null-forgiving operator causes a new compiler warning.**

\* The *inline assertion* is determined when all the conditions are met:

- the method name starts with "AssertNotNull"
- the method is an extension method
- the method has single parameter
- the method's parameter type equals to the return value type
- the method is annotated with `[NotNull]`
- the method is annotated with `[DebuggerStepThrough]`

:bulb: The analyzer can be deactivated in the ReSharper Options dialog.
