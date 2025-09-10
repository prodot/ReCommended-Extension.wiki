Show a suggestion when the base type declaration can be omitted.

## Example

``` csharp

class A : object // redundant "object"
{
}

class A // after applying the quick fix
{
} 
```

> [!TIP]
> A quick fix is available to remove the redundant base type declaration.

> [!NOTE]
> The analyzer can be configured or deactivated in the ReSharper Options or Rider Settings dialog.