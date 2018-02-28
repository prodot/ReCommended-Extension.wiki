The following object types should never be used as `lock` monitors:

- `string`
- arrays of value types
- `MarshalByRefObject` derivatives
- `ExecutionEngineException`
- `OutOfMemoryException` or derivatives
- `MemberInfo` derivatives
- `ParameterInfo` or derivatives
- `Thread`

:bulb: The analyzer can be deactivated in the ReSharper Options dialog.

## References

- [CA2002: Do not lock on objects with weak identity](https://docs.microsoft.com/en-us/visualstudio/code-quality/ca2002-do-not-lock-on-objects-with-weak-identity)
