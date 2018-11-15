Suggests using more appropriate visibility for `internal` constructors in abstract classes.

## Applies to

- `internal` constructors in `internal` abstract classes (should become `protected`)
- `internal` constructors in `public` abstract classes (should become `private protected`)

:bulb: The quick-fix is available to change the visibility.

## Note

The analyzer is only active when C# 7.2 is used.

:bulb: The analyzer can be deactivated in the ReSharper Options dialog.
