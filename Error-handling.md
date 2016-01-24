### ERROR

Each error has a message and optionally has a parent (used for generating traces for the error). They can be created by either using `make` or `make_with_parent`.

### ERROR_HANDLER

Error handlers allow to report errors and to register arbitrary callbacks that are called when errors are reported. In etar, all classes that may report errors inherit from `ERROR_HANDLER` and report the errors using `report_error`, `report_new_error` or `report_error_with_parent`. If an attribute may report errors, the class inherits form `ERROR_HANDLER` as well, and registers itself as a callback:

(from `ARCHIVE.default_create`)
```
header_parser.register_error_callback (agent report_error_with_parent ("Header parser failed", ?))
storage_backend.register_error_callback (agent report_error_with_parent ("Storage backend failed", ?))
```

Like this errors cascade and generate a trace, which makes it easy to find out, where the error was reported.