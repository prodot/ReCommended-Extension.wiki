# Redundant invocation of property change notifiers from class constructors

Show a warning when a method annotated with the `[NotifyPropertyChangedInvocator]` attribute is invoked from the class constructor.

:bulb: The quick-fix is available to remove the invocation.

:bulb: The analyzer can be deactivated in the ReSharper Options dialog. Just set the corresponding inspection severity to "Do not show".
