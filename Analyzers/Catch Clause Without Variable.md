Catching the `Exception` without declaring an exception variable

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

> [!TIP]
> A quick fix is available to remove the exception type declaration.

> [!NOTE]
> The analyzer can be configured or deactivated in the ReSharper Options or Rider Settings dialog.