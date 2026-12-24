# Ideas

- **Async factories**: Support async factories. Factories are currently synchronous.
- **Compile-time registration validation**: Catch unregistered dependencies before runtime, for example with a macro or build plugin.
- **TaskLocal instead of overrides**: Explore `TaskLocal` as a replacement for overrides.
- **Simplify forwarding**: Replace the `@retroactive` conformance pattern of forwarding with a registration-based API.
- **Scoped containers**: Support scoped or child containers for per-feature or per-screen dependency lifetimes.
- **Parallel testing**: Allow multiple containers, so tests can run in parallel.

## Unreviewed

- **Tests with `swift test`**: Let the tests run with `swift test`, or document that they need `xcodebuild`. `ProcessInfo.isTest` of `snap-foundation` relies on an environment variable that `swift test` does not set, so the first override traps.
- **Release instances outside of the lock**: `override`, `overrideResettingAll` and `reset()` release the instances they remove while the container holds its lock. An instance that resolves a dependency in its `deinit` stops the process.
