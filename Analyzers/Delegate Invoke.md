Show a suggestion when the `Invoke` method is used on delegate types.

## Quick Fix
- Remove the `Invoke`

## Example

``` csharp
Action action = ... // not null

action.Invoke(); // redundant "Invoke"

action(); // after applying the quick fix
```

## Exceptions

``` csharp
Action action = null

action?.Invoke(); // "Invoke" is not redundant
```

:bulb: The analyzer can be deactivated in the ReSharper Options dialog.
