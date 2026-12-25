# Override During a Build

## Goal

An override that is set while a dependency is being built does not end in an endless recursion.

## Motivation

This is a bug: when a factory or the `init` of a dependency overrides another dependency, resolving it repeats the build until the process crashes, without a message that names the cause. It affects tests and previews, since only they can override.

## Requirements

- Resolving such a dependency either returns a value or traps with a message that names the cause.
- An override set by another thread during a build still discards the build, so no outdated instance is cached.

## References

- **Cause**: `resolve(_:)` in `Sources/SnapDependencies/Dependencies+Container.swift` discards a build when `overrideVersion` changed in the meantime, and builds again. A build that sets an override changes the version itself, so this never ends.
- **Reproduction**: on `7e7e6e4`, resolving `\.outer` crashes after `Dependencies.override(\.outer) { Dependencies.override(\.service) { Service() }; return Outer() }`. The same happens when the `init` of `Outer` sets the override.
- **Not covered by [cycle-detection](../cycle-detection/)**: a check for a key path that is already being built does not find it, since each build ends before the next one starts.
- **Tried fix**: a trap in the override functions while the current thread builds a dependency. It catches each case, and the existing tests pass. It also traps when a factory overrides its own key path, which works today.
