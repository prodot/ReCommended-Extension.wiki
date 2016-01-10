## Redundant Assertion

If known at some point that x is not `null`, highlight the assertion as redundant:
- `Debug.Assert(x != null)`
- `Contract.Assert(x != null)`
- `.AssertNotNull(x)`*

:bulb: The context action is always available to remove the assertion.

\* The so-called *inline assertion* is determined when all the conditions are met:

- the method name starts with "AssertNotNull"
- the method is an extension method
- the method has single parameter
- the method's parameter type equals to the return value type
- the method is annotated with `[NotNull]`
- the method is annotated with `[DebuggerStepThrough]`

:bulb: The analyzer can be deactivated in the ReSharper Options dialog. Just set the corresponding inspection severity to "Do not show".
