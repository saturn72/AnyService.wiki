You may use `ILogManager` instance to persist runtime `LogRecord`s to represent logging info to be saved.

Beside the direct usage of `ILogManager` there is dedicated enpoint wrapping `ILogManager` logic and expose it.
To enable `LogRecordController` (placed in `AnyService.Controllers` namspace and directory) set the value of `UseLogRecordEndpoint` to `true` and use `__log` `URI`.