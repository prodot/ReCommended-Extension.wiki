Catching the `Exception` without declaring the exception variable

``` csharp
try
{
    ...
}
catch (Exception) // '(Exception)' is redundant
{
    ...
}
```

is redundant and can be omitted:

``` csharp
try
{
    ...
}
catch
{
    ...
}
```

:bulb: The quick fix is available to remove the exception type declaration.

:bulb: The analyzer can be deactivated in the ReSharper Options dialog.
