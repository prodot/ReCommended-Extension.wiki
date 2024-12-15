Show a suggestion when the base type declaration can be omitted.

## Quick Fix
- Remove redundant `object`

## Example

``` csharp

class A : object // redundant "object"
{
}

class A // after applying the quick fix
{
} 
```

:bulb: The analyzer can be deactivated in the ReSharper Options dialog.