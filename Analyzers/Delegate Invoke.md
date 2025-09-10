Show a suggestion when the `Invoke` method is used on delegate types.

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

> [!TIP]
> A quick fix is available to remove the `Invoke` method call.

> [!NOTE]
> The analyzer can be configured or deactivated in the ReSharper Options or Rider Settings dialog.