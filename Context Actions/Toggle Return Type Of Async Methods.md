Replaces return types of async methods:

- `Task` to `ValueTask` (and vice versa)
- `Task<T>` to `ValueTask<T>` (and vice versa)

Applies to:

- non-inherited async methods
- local functions