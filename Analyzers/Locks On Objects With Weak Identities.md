The following object types should never be used as `lock` monitors:

- `string`
- arrays of value types
- `MarshalByRefObject` derivatives
- `ExecutionEngineException`
- `OutOfMemoryException` or derivatives
- `StackOverflowException`
- `MemberInfo` derivatives
- `ParameterInfo` or derivatives
- `Thread`
- `this`

:bulb: The analyzer can be deactivated in the ReSharper Options dialog.

## References

- [CA2002: Do not lock on objects with weak identity](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca2002)
