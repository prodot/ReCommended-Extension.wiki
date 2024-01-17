Suggests using a more appropriate visibility for `internal` constructors in abstract classes.

## Applies to

- `internal` constructors in `internal` abstract classes (should become `protected`)
- `internal` constructors in `public` abstract classes (should become `private protected`)

:bulb: A quick-fix is available to change the visibility.

## Note

The analyzer is only active when C# 7.2 or higher is used.

:bulb: The analyzer can be deactivated in the ReSharper Options dialog.
