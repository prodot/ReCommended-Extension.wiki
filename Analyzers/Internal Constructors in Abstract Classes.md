Suggests using a more appropriate visibility for `internal` constructors in abstract classes.

## Applies to

- `internal` constructors in `internal` abstract classes (should become `protected`)
- `internal` constructors in `public` abstract classes (should become `private protected`)

> [!TIP]
> A quick-fix is available to change the visibility.

> [!NOTE]
> The analyzer is only active when C# 7.2 or higher is used.

> [!NOTE]
> The analyzer can be configured or deactivated in the ReSharper Options or Rider Settings dialog.