# Release Instances Outside of the Lock

## Goal

An instance that resolves a dependency in its `deinit` can be removed from the container without stopping the process.

## Motivation

This is a bug: `override`, `overrideResettingAll` and `reset()` release what they remove while the container holds its lock. If that runs a `deinit` that resolves a dependency, the container takes the lock a second time and the process stops, without a message that names the cause. It affects tests and previews, since only they can override or reset.

## Requirements

- None of the three functions stops the process, in a debug and in an optimized build.
- This covers a cached instance and an instance only held by the factory of an override.
- After `reset()`, no override applies, also when such a `deinit` resolved the overridden dependency during the reset.

## References

- **Cause**: the closures passed to `lock.withLock` in `override`, `resetResolutions()` and `resetOverrides()` of `Sources/SnapDependencies/Dependencies+Container.swift` drop the last reference to the removed values.
- **Reproduction**: on `4a73058`, each of these stops the process in `_os_unfair_lock_recursive_abort`:
  - Resolve an instance with such a `deinit`, then override its key path, call `overrideResettingAll` for another one or call `reset()`.
  - Override a key path with a factory that captures such an instance, then override it again or call `reset()`.
- **Tried fix**: with all three parts, the requirements are met in both builds and the existing tests pass.
  - Return the removed values from `lock.withLock`, so they are released afterwards. Alone, this works in a debug build, but an optimized build still stops in four of the five cases. Tests in a debug build do not show it.
  - Keep the values alive after the lock with `withExtendedLifetime`.
  - Remove the instances and the overrides in one step in `reset()`. Otherwise the `deinit` runs between the two steps, and the container caches an instance of the old override that stays after the reset.
