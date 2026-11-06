# Changelog

## Unreleased

Internal only: the public API and the error codes are unchanged. The message of an unexpected
failure now names the exception type (`"IllegalStateException: …"`, from `ModuleReply.err`).

- `native/android/StorageSecureModule.java` replies through the host runtime's `com.canopyhost.ModuleReply`
  (`ok`, `err`, `serialWorker`) instead of its own copies of those helpers.
