Suggests using the `??=` operator.

## Analyzer

Highlights the `if` keyword, if one the following patterns is detected:

``` csharp
if (x == null)
{
    x = expression;
}
```

or

``` csharp
if (x is null)
{
    x = expression;
}
```

## Applies to

`if` statements

## Quick Fixes
- Replace with compound assignment

**Note**: When the `==` operator is redefined the analyzer assumes that the implementation is _correct_.

:bulb: The analyzer can be deactivated in the ReSharper Options dialog.