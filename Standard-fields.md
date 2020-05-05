In addition to data logged using `WithField` or `WithFields`, some fields are automatically added to all logging events:

1. `caller` - The filename and line number where the event occurred.
1. `error` - The error value passed via `WithError(error)`, if any.
1. `host` - The value of the `HOSTNAME` environment variable, if any.
1. `level` - The logging level of the event. E.g. `info`.
1. `msg` - The log message passed to `Info`, `Warn`, `Error`, `Fatal`, or `Panic`.
1. `time` - The timestamp when the entry was created.
1. `trace` - When enabled, trace contains the full backtrace of the event.

Each of these fields can be [[disabled or renamed|Standard-formatter-properties]] if necessary.
